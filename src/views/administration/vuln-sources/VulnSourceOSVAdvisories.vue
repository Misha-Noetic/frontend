<template>
  <b-card no-body :header="header">
    <b-card-body>
      <img alt="OSV logo" src="@/assets/img/osv-logo.png" width="65" />
      <hr />
      <c-switch
        color="primary"
        id="vulnsourceEnabled"
        label
        v-bind="labelIcon"
        v-model="vulnsourceEnabled"
        :disabled="enabledEcosystems.length === 0"
      />
      {{ $t('admin.vulnsource_osv_advisories_enable') }}
      <br />
      <c-switch
        color="primary"
        id="aliasSyncEnabled"
        label
        v-bind="labelIcon"
        v-model="aliasSyncEnabled"
        :title="$t('admin.vulnsource_alias_sync_enable_tooltip')"
        :disabled="!vulnsourceEnabled"
      />
      {{ $t('admin.vulnsource_alias_sync_enable') }}
      <p class="font-sm text-muted">
        <span class="fa fa-warning">&nbsp;</span>
        <a :href="aliasGitHubIssueUrl" target="_blank">{{
          $t('admin.vulnsource_osv_alias_sync_warning')
        }}</a>
      </p>
      <hr />
      {{ $t('admin.vulnsource_osv_advisories_desc') }}
      <hr />
      <b-validated-input-group-form-input
        id="nvd-feeds-url"
        :label="$t('admin.vulnsource_osv_base_url')"
        input-group-size="mb-3"
        rules="required"
        type="text"
        v-model="osvBaseUrl"
        lazy="true"
      />
      <hr />
      <b-form-group label="Ecosystems">
        <div class="list-group" style="width: 40%">
          <span v-for="ecosystem in enabledEcosystems" :key="ecosystem">
            <actionable-list-group-item
              :value="ecosystem"
              :delete-icon="true"
              @actionClicked="removeEcosystem(ecosystem)"
            />
          </span>
          <actionable-list-group-item
            :add-icon="true"
            @actionClicked="$root.$emit('bv::show::modal', 'ecosystemModal')"
          />
        </div>
      </b-form-group>
      <hr />
      <b-form-group label="Mirror sync cadence (hours)">
        <b-form-input
          id="mirrorCadence"
          type="number"
          v-model.number="mirrorCadence"
          min="1"
          max="168"
          style="width: 120px"
        />
        <p class="font-sm text-muted mt-1">
          <span class="fa fa-question-circle">&nbsp;</span>
          How often the OSV mirror syncs automatically (in hours).
        </p>
      </b-form-group>
    </b-card-body>
    <b-card-footer>
      <b-button
        :disabled="this.vulnsourceEnabled && !this.osvBaseUrl"
        variant="outline-primary"
        class="px-4"
        @click="saveUrl"
      >
        {{ $t('message.update') }}
      </b-button>
      <b-button
        variant="outline-success"
        class="px-4 ml-2"
        :disabled="isSyncing"
        @click="triggerSync"
      >
        <span v-if="isSyncing">
          <b-spinner small type="grow" /> Syncing...
        </span>
        <span v-else>
          <span class="fa fa-refresh"></span> Sync Now
        </span>
      </b-button>
    </b-card-footer>
    <ecosystem-modal v-on:selection="updateEcosystem" />
  </b-card>
</template>
<script>
import { Switch as cSwitch } from '@coreui/vue';
import common from '../../../shared/common';
import configPropertyMixin from '../mixins/configPropertyMixin';
import EcosystemModal from './EcosystemModal';
import ActionableListGroupItem from '../../components/ActionableListGroupItem.vue';
import BValidatedInputGroupFormInput from '../../../forms/BValidatedInputGroupFormInput';

export default {
  mixins: [configPropertyMixin],
  props: {
    header: String,
  },
  components: {
    cSwitch,
    EcosystemModal,
    ActionableListGroupItem,
    BValidatedInputGroupFormInput,
  },
  data() {
    return {
      vulnsourceEnabled: false,
      aliasSyncEnabled: false,
      aliasGitHubIssueUrl: 'https://github.com/google/osv.dev/issues/888',
      osvBaseUrl: '',
      ecosystemConfig: null,
      enabledEcosystems: [],
      mirrorCadence: 24,
      isSyncing: false,
      syncPollInterval: null,
      labelIcon: {
        dataOn: '\u2713',
        dataOff: '\u2715',
      },
    };
  },
  watch: {
    vulnsourceEnabled(toggleChange) {
      if (toggleChange === false) {
        this.enabledEcosystems = [];
        this.updateConfigProperties([
          {
            groupName: 'vuln-source',
            propertyName: 'google.osv.enabled',
            propertyValue: null,
          },
        ]);
      }
    },
  },
  methods: {
    removeEcosystem: function (ecosystem) {
      this.enabledEcosystems = this.enabledEcosystems.filter(
        (e) => e !== ecosystem,
      );
      this.vulnsourceEnabled = this.enabledEcosystems.length !== 0;
    },
    updateEcosystem: function (ecosystems) {
      this.$root.$emit('bv::hide::modal', 'ecosystemModal');
      for (let i = 0; i < ecosystems.length; i++) {
        let ecosystem = ecosystems[i];
        this.enabledEcosystems.push(ecosystem.name);
      }
      this.vulnsourceEnabled = this.enabledEcosystems.length !== 0;
    },
    saveUrl: function () {
      this.updateConfigProperties([
        {
          groupName: 'vuln-source',
          propertyName: 'google.osv.base.url',
          propertyValue: this.osvBaseUrl,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'google.osv.enabled',
          propertyValue: this.enabledEcosystems.join(';'),
        },
        {
          groupName: 'vuln-source',
          propertyName: 'google.osv.alias.sync.enabled',
          propertyValue: this.aliasSyncEnabled,
        },
        {
          groupName: 'task-scheduler',
          propertyName: 'osv.mirror.cadence',
          propertyValue: String(this.mirrorCadence),
        },
      ]);
    },
    triggerSync: function () {
      this.isSyncing = true;
      let url = `${this.$api.BASE_URL}/${this.$api.URL_MIRROR}/osv`;
      this.axios
        .post(url)
        .then((response) => {
          this.$toastr.s('OSV mirror sync triggered');
          let token = response.data.token;
          this.pollSyncStatus(token);
        })
        .catch((error) => {
          this.isSyncing = false;
          this.$toastr.w('Failed to trigger OSV sync');
        });
    },
    pollSyncStatus: function (token) {
      this.syncPollInterval = setInterval(() => {
        let url = `${this.$api.BASE_URL}/api/v1/event/token/${token}`;
        this.axios
          .get(url)
          .then((response) => {
            if (response.data.processing === false) {
              clearInterval(this.syncPollInterval);
              this.syncPollInterval = null;
              this.isSyncing = false;
              this.$toastr.s('OSV mirror sync completed');
            }
          })
          .catch(() => {
            clearInterval(this.syncPollInterval);
            this.syncPollInterval = null;
            this.isSyncing = false;
          });
      }, 5000);
    },
  },
  beforeDestroy() {
    if (this.syncPollInterval) {
      clearInterval(this.syncPollInterval);
    }
  },
  created() {
    this.axios.get(this.configUrl).then((response) => {
      let configItems = response.data.filter(function (item) {
        return (
          item.groupName === 'vuln-source' ||
          item.groupName === 'task-scheduler'
        );
      });
      for (let i = 0; i < configItems.length; i++) {
        let item = configItems[i];
        switch (item.propertyName) {
          case 'google.osv.enabled':
            this.ecosystemConfig = item.propertyValue;
            this.vulnsourceEnabled = this.ecosystemConfig != null;
            break;
          case 'google.osv.alias.sync.enabled':
            this.aliasSyncEnabled = common.toBoolean(item.propertyValue);
            break;
          case 'google.osv.base.url':
            this.osvBaseUrl = item.propertyValue;
            break;
          case 'osv.mirror.cadence':
            this.mirrorCadence = parseInt(item.propertyValue) || 24;
            break;
        }
      }
      if (this.ecosystemConfig) {
        this.enabledEcosystems = this.ecosystemConfig
          .split(';')
          .map((ecosystem) => ecosystem.trim());
      }
    });
  },
};
</script>
