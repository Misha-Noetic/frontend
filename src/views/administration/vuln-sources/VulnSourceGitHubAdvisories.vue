<template>
  <b-card no-body :header="header">
    <b-card-body>
      <img alt="GitHub logo" src="@/assets/img/github-logo.svg" width="65" />
      <hr />
      <c-switch
        :disabled="!this.vulnsourceEnabled && !this.apitoken"
        color="primary"
        id="vulnsourceEnabled"
        label
        v-bind="labelIcon"
        v-model="vulnsourceEnabled"
      />
      {{ $t('admin.vulnsource_github_advisories_enable') }}
      <br />
      <c-switch
        color="primary"
        id="aliasSyncEnabled"
        label
        v-bind="labelIcon"
        v-model="aliasSyncEnabled"
        :title="$t('admin.vulnsource_alias_sync_enable_tooltip')"
        :disabled="!this.vulnsourceEnabled"
      />
      {{ $t('admin.vulnsource_alias_sync_enable') }}
      <b-validated-input-group-form-input
        id="github-advisories-apitoken"
        :label="$t('admin.personal_access_token')"
        input-group-size="mb-3"
        rules="required"
        type="password"
        v-model="apitoken"
        lazy="true"
      />
      <hr />
      {{ $t('admin.vulnsource_github_advisories_desc') }}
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
          How often the GitHub Advisories mirror syncs automatically (in hours).
        </p>
      </b-form-group>
    </b-card-body>
    <b-card-footer>
      <b-button
        :disabled="this.vulnsourceEnabled && !this.apitoken"
        @click="saveChanges"
        class="px-4"
        variant="outline-primary"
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
  </b-card>
</template>

<script>
import { Switch as cSwitch } from '@coreui/vue';
import BValidatedInputGroupFormInput from '../../../forms/BValidatedInputGroupFormInput';
import common from '../../../shared/common';
import configPropertyMixin from '../mixins/configPropertyMixin';

export default {
  mixins: [configPropertyMixin],
  props: {
    header: String,
  },
  components: {
    cSwitch,
    BValidatedInputGroupFormInput,
  },
  data() {
    return {
      vulnsourceEnabled: false,
      aliasSyncEnabled: false,
      apitoken: '',
      mirrorCadence: 24,
      isSyncing: false,
      syncPollInterval: null,
      labelIcon: {
        dataOn: '\u2713',
        dataOff: '\u2715',
      },
    };
  },
  methods: {
    saveChanges: function () {
      this.updateConfigProperties([
        {
          groupName: 'vuln-source',
          propertyName: 'github.advisories.enabled',
          propertyValue: this.vulnsourceEnabled,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'github.advisories.alias.sync.enabled',
          propertyValue: this.aliasSyncEnabled,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'github.advisories.access.token',
          propertyValue: this.apitoken,
        },
        {
          groupName: 'task-scheduler',
          propertyName: 'ghsa.mirror.cadence',
          propertyValue: String(this.mirrorCadence),
        },
      ]);
    },
    triggerSync: function () {
      this.isSyncing = true;
      let url = `${this.$api.BASE_URL}/${this.$api.URL_MIRROR}/github`;
      this.axios
        .post(url)
        .then((response) => {
          this.$toastr.s('GitHub Advisories mirror sync triggered');
          let token = response.data.token;
          this.pollSyncStatus(token);
        })
        .catch((error) => {
          this.isSyncing = false;
          this.$toastr.w('Failed to trigger GitHub Advisories sync');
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
              this.$toastr.s('GitHub Advisories mirror sync completed');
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
          case 'github.advisories.enabled':
            this.vulnsourceEnabled = common.toBoolean(item.propertyValue);
            break;
          case 'github.advisories.alias.sync.enabled':
            this.aliasSyncEnabled = common.toBoolean(item.propertyValue);
            break;
          case 'github.advisories.access.token':
            this.apitoken = item.propertyValue;
            break;
          case 'ghsa.mirror.cadence':
            this.mirrorCadence = parseInt(item.propertyValue) || 24;
            break;
        }
      }
    });
  },
};
</script>
