<script>
import { mapActions } from 'vuex'
import IFXItemCreateEditMixin from '@/components/item/IFXItemCreateEditMixin'
import IFXItemSelectList from '@/components/item/IFXItemSelectList'
import IFXOrganizationMixin from '@/components/organization/IFXOrganizationMixin'
import IFXSelectableContact from '@/components/contact/IFXSelectableContact'
import IFXSelectableUser from '@/components/user/IFXSelectableUser'
import IFXPageActionBar from '@/components/page/IFXPageActionBar'

export default {
  name: 'IFXOrganizationCreateEdit',
  mixins: [IFXOrganizationMixin, IFXItemCreateEditMixin],
  components: {
    IFXItemSelectList,
    IFXSelectableContact,
    IFXSelectableUser,
    IFXPageActionBar,
  },
  data() {
    return {
      allUsers: [],
      allContacts: [],
      formName: 'organizationForm',
    }
  },
  methods: {
    ...mapActions(['showMessage']),
    async checkValidForm() {
      await this.$refs[this.formName].validate()
    },
    async init() {
      this.item = await this.getItem()
      if (!this.item.id) {
        this.item.orgTree = 'Harvard'
      }
      this.cachedItem = JSON.stringify(this.apiRef.decompose(this.item))
      this.allUsers = await this.$api.skinnyUser.getList()
      this.$api.contact.getList().then((res) => {
        this.allContacts = res
      })
    },
    async submit() {
      // Must do validation explicitly for nested fields
      const { valid } = await this.$refs[this.formName].validate()
      if (valid) {
        if (this.isEditing) this.submitUpdate()
        else this.submitSave()
      }
    },
    hasItemChanged() {
      const initial = JSON.stringify(this.apiRef.decompose(this.item))
      // cachedOrganization should already be decomposed and stringified
      return initial !== this.cachedItem
    },
  },
  computed: {
    isIfxOrg() {
      // Is this Organization from Nanites?
      return !!this.item.ifxOrg
    },
    title() {
      return `${this.item.name} (a ${this.item.orgTree} ${this.item.rank})`
    },
    orgTreeRules() {
      return [
        (v) => !v || 'Org tree is required',
      ]
    },
  },
}
</script>

<template>
  <v-container v-if="!isLoading">
    <IFXPageHeader>
      <template #title>{{ title }}</template>
      <template #content>{{ description }}</template>
    </IFXPageHeader>
    <v-container>
      <v-row v-if="errors && errors.non_field_errors">
        <v-col>
          <v-alert colored-border elevation="2" closable :value="true" type="error">{{ errors.non_field_errors }}</v-alert>
        </v-col>
      </v-row>
      <v-row>
        <v-col>
          <v-form v-model="isValid" :ref="formName">
            <v-row>
              <v-col>
                <v-text-field
                  v-model="item.name"
                  label="Name"
                  data-cy="name"
                  :rules="formRules.generic"
                  :error-messages="errors.name"
                  required
                  class="required"
                ></v-text-field>
              </v-col>
              <v-col>
                <v-select
                  v-model="item.rank"
                  label="Rank"
                  data-cy="rank"
                  :rules="formRules.generic"
                  :error-messages="errors.rank"
                  :items="apiRef.validRanks"
                  item-title="text"
                  item-value="value"
                  required
                  class="required"
                ></v-select>
              </v-col>
              <v-col>
                <v-text-field
                  v-model="item.orgTree"
                  label="Org tree"
                  data-cy="org-tree"
                  :rules="formRules.generic"
                  :error-messages="errors.org_tree"
                  required
                  class="required"
                ></v-text-field>
              </v-col>
            </v-row>
            <v-row>
              <v-col>
                <v-text-field
                  v-model="item.customerId"
                  label="Accounts Receivable Customer Number"
                  data-cy="customer-id"
                  :error-messages="errors.application_key"
                >
                </v-text-field>
              </v-col>
              <v-col>
                <v-text-field
                  v-model="item.addressId"
                  label="Accounts Receivable Address ID"
                  data-cy="address-id"
                >
                </v-text-field>
              </v-col>
            </v-row>
            <v-row v-if="item.id">
              <v-col>
                <IFXItemSelectList title="Users" v-model:items="item.users" :getEmptyItem="$api.organizationUser.create">
                  <template #default="{ item }">
                    <IFXSelectableUser :allItems="allUsers" :item="item" :errors="errors" />
                  </template>
                </IFXItemSelectList>
              </v-col>
            </v-row>
            <v-row v-if="item.id">
              <v-col>
                <IFXItemSelectList
                  title="Contacts"
                  v-model:items="item.contacts"
                  :getEmptyItem="$api.organizationContact.create"
                >
                  <template #default="{ item }">
                    <IFXSelectableContact
                      :allItems="allContacts"
                      :item="item"
                      :errors="errors"
                      @check-valid-form="checkValidForm()"
                    />
                  </template>
                </IFXItemSelectList>
              </v-col>
            </v-row>
            <v-row justify="end">
              <v-col class="flex flex-grow-1 flex-grow-0">&nbsp;</v-col>
              <v-col>
                <IFXPageActionBar btnType="submit" :disabled="!isSubmittable" @action="submit" :submitting="submitting" />
              </v-col>
            </v-row>
          </v-form>
        </v-col>
      </v-row>
    </v-container>
  </v-container>
</template>