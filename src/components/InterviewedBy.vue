<template>
  <div class="interviewed-by">
    <label class="label">Interviewed by</label>
    <b-field>
      <b-autocomplete
        v-model="interviewedBy"
        :data="owners"
        @select="option => (selected = option)"
      >
        <template slot="empty">No results found</template>
      </b-autocomplete>
    </b-field>
  </div>
</template>

<script>
export default {
  name: 'InterviewedBy',
  data() {
    return {
      getOwnersUrl:
        'https://93465df339364f8aba1cf16ff9c398.ff.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/998c4fc067944642af3f6f08b2d929a9/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=PGkSq7NJC1zeI1AGhKNsw8qskqBXp4AelCf5psasqIo'
    }
  },
  methods: {
    getOwners() {
      this.$axios
        .post(this.getOwnersUrl)
        .then(result => {
          this.$store.dispatch('setOwners', result.data)
        })
        .catch(error => console.log(error))
    }
  },
  computed: {
    interviewedBy: {
      get() {
        return this.$store.getters.contactValue('interviewed_by')
      },
      set(value) {
        let oldValue = this.$store.getters.contactValue('interviewed_by')
        if (oldValue === value) {
          return
        }
        this.$store.dispatch('setProperty', { name: 'interviewed_by', value })
      }
    },
    owners() {
      let owners = this.$store.getters.owners.map(
        o => `${o.firstName} ${o.lastName}`
      )

      if (!owners) {
        return []
      }
      return owners.filter(owner => {
        return (
          owner
            .toString()
            .toLowerCase()
            .indexOf(this.interviewedBy.toLowerCase()) >= 0
        )
      })
    }
  },
  created() {
    this.getOwners()
  }
}
</script>
