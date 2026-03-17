<template>
  <b-card no-body :header="header">
    <b-card-body>
      <c-switch
        :disabled="!this.vulnsourceEnabled && !this.nvdFeedsUrl"
        id="vulnsourceEnabled"
        color="primary"
        v-model="vulnsourceEnabled"
        label
        v-bind="labelIcon"
      />
      {{ $t('admin.vulnsource_nvd_enable') }}
      <hr />
      {{ $t('admin.vulnsource_nvd_desc') }}
      <br /><br />
      {{ $t('admin.vulnsource_nvd_notice') }}
      <hr />
      <b-validated-input-group-form-input
        id="nvd-feeds-url"
        :label="$t('admin.vulnsource_nvd_feeds_url')"
        input-group-size="mb-3"
        rules="required"
        type="text"
        v-model="nvdFeedsUrl"
        lazy="true"
      />
      <hr />
      <c-switch
        id="nvdApiEnabled"
        color="primary"
        v-model="nvdApiEnabled"
        label
        v-bind="labelIcon"
      />
      {{ $t('admin.nvd_enable_mirroring_via_api') }}
      <p class="font-sm text-muted">
        <span class="fa fa-question-circle">&nbsp;</span>
        <a :href="nvdApiWhyEnableUrl" target="_blank">{{
          $t('admin.nvd_why_enable_api_help')
        }}</a>
      </p>
      <c-switch
        :disabled="!this.nvdApiEnabled"
        id="nvdApiDownloadFeeds"
        color="primary"
        v-model="nvdApiDownloadFeeds"
        label
        v-bind="labelIcon"
      />
      {{ $t('admin.nvd_additionally_download_feeds') }}
      <p class="font-sm text-muted">
        <span class="fa fa-question-circle">&nbsp;</span>
        {{ $t('admin.nvd_additionally_download_feeds_help') }}
        <code>/mirror/nvd</code>
      </p>
      <b-validated-input-group-form-input
        id="nvdApiEndpoint"
        label="API endpoint"
        input-group-size="mb-3"
        v-model="nvdApiEndpoint"
        lazy="true"
      />
      <b-validated-input-group-form-input
        id="nvdApiKey"
        label="API key"
        input-group-size="mb-3"
        type="password"
        v-model="nvdApiKey"
        lazy="true"
      />
      <p class="font-sm text-muted">
        <span class="fa fa-question-circle">&nbsp;</span>
        <a :href="nvdApiRequestApiKeyUrl" target="_blank">{{
          $t('admin.nvd_request_api_key_help')
        }}</a>
      </p>
      <b-form-group :label="$t('admin.nvd_api_last_modification')">
        <b-input-group>
          <b-form-datepicker
            id="nvdApiLastModifiedDate"
            v-model="nvdApiLastModifiedDate"
            :date-format-options="{
              year: 'numeric',
              month: 'numeric',
              day: 'numeric',
            }"
            :min="nvdApiLastModifiedDateMin"
            :max="nvdApiLastModifiedDateMax"
            locale="en-GB"
            :reset-button="true"
            :show-decade-nav="true"
          />
          <b-form-timepicker
            id="nvdApiLastModifiedTime"
            v-model="nvdApiLastModifiedTime"
            locale="en-GB"
            :reset-button="true"
          />
        </b-input-group>
      </b-form-group>
      <p class="font-sm text-muted">
        <span class="fa fa-question-circle">&nbsp;</span>
        {{ $t('admin.nvd_api_last_modification_help') }}
      </p>
      <p class="font-sm text-muted">
        <span class="fa fa-warning">&nbsp;</span>
        {{ $t('admin.nvd_api_last_modification_warning') }}
      </p>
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
          How often the NVD mirror syncs automatically (in hours).
        </p>
      </b-form-group>
    </b-card-body>
    <b-card-footer>
      <b-button
        :disabled="this.vulnsourceEnabled && !this.nvdFeedsUrl"
        variant="outline-primary"
        class="px-4"
        @click="saveChanges"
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
import BInputGroupFormDatepicker from '../../../forms/BInputGroupFormDatepicker';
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
    BInputGroupFormDatepicker,
  },
  data() {
    return {
      vulnsourceEnabled: false,
      nvdFeedsUrl: '',
      nvdApiEnabled: false,
      nvdApiDownloadFeeds: false,
      nvdApiEndpoint: '',
      nvdApiKey: '',
      nvdApiLastModifiedDate: '',
      nvdApiLastModifiedDateMin: new Date(1999, 1, 1),
      nvdApiLastModifiedDateMax: new Date(
        new Date().getFullYear(),
        new Date().getMonth(),
        new Date().getDate(),
      ),
      nvdApiLastModifiedTime: '',
      nvdApiWhyEnableUrl: 'https://nvd.nist.gov/General/News/change-timeline',
      nvdApiRequestApiKeyUrl:
        'https://nvd.nist.gov/developers/request-an-api-key',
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
          propertyName: 'nvd.enabled',
          propertyValue: this.vulnsourceEnabled,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.feeds.url',
          propertyValue: this.nvdFeedsUrl,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.api.enabled',
          propertyValue: this.nvdApiEnabled,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.api.download.feeds',
          propertyValue: this.nvdApiDownloadFeeds,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.api.url',
          propertyValue: this.nvdApiEndpoint,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.api.key',
          propertyValue: this.nvdApiKey,
        },
        {
          groupName: 'vuln-source',
          propertyName: 'nvd.api.last.modified.epoch.seconds',
          propertyValue: this.getApiLastModifiedEpochSeconds(),
        },
        {
          groupName: 'task-scheduler',
          propertyName: 'nist.mirror.cadence',
          propertyValue: String(this.mirrorCadence),
        },
      ]);
    },
    getApiLastModifiedEpochSeconds() {
      if (!this.nvdApiLastModifiedDate) {
        return 0;
      } else if (!this.nvdApiLastModifiedTime) {
        let lastModifiedDateTime = Date.parse(
          `${this.nvdApiLastModifiedDate}T00:00:00Z`,
        );
        return lastModifiedDateTime ? lastModifiedDateTime / 1000 : 0;
      }
      let lastModifiedDateTime = Date.parse(
        `${this.nvdApiLastModifiedDate}T${this.nvdApiLastModifiedTime}Z`,
      );
      return lastModifiedDateTime ? lastModifiedDateTime / 1000 : 0;
    },
    triggerSync: function () {
      this.isSyncing = true;
      let url = `${this.$api.BASE_URL}/${this.$api.URL_MIRROR}/nvd`;
      this.axios
        .post(url)
        .then((response) => {
          this.$toastr.s('NVD mirror sync triggered');
          let token = response.data.token;
          this.pollSyncStatus(token);
        })
        .catch((error) => {
          this.isSyncing = false;
          this.$toastr.w('Failed to trigger NVD sync');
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
              this.$toastr.s('NVD mirror sync completed');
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
          case 'nvd.enabled':
            this.vulnsourceEnabled = common.toBoolean(item.propertyValue);
            break;
          case 'nvd.feeds.url':
            this.nvdFeedsUrl = item.propertyValue;
            break;
          case 'nvd.api.enabled':
            this.nvdApiEnabled = common.toBoolean(item.propertyValue);
            break;
          case 'nvd.api.download.feeds':
            this.nvdApiDownloadFeeds = common.toBoolean(item.propertyValue);
            break;
          case 'nvd.api.url':
            this.nvdApiEndpoint = item.propertyValue;
            break;
          case 'nvd.api.key':
            this.nvdApiKey = item.propertyValue;
            break;
          case 'nvd.api.last.modified.epoch.seconds':
            let epochSeconds = parseInt(item.propertyValue);
            if (!epochSeconds) {
              continue;
            }
            let date = new Date(0);
            date.setUTCSeconds(epochSeconds);
            this.nvdApiLastModifiedDate = date.toISOString().split('T')[0];
            this.nvdApiLastModifiedTime = date
              .toISOString()
              .split('T')[1]
              .split('.')[0];
            break;
          case 'nist.mirror.cadence':
            this.mirrorCadence = parseInt(item.propertyValue) || 24;
            break;
        }
      }
    });
  },
};
</script>
