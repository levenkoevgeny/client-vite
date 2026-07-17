<template>
  <div class="container-fluid">
    <div class="d-flex flex-row">
      <div></div>
      <div></div>
      <h3>
        {{ currentQueueData.queue_name }}

        <QueueInfo :queue-data="currentQueueData" />
      </h3>
    </div>

    <div class="row">
      <div class="col-6"></div>
      <div class="col-6">
        <button
          class="btn btn-primary"
          :class="{
            disabled:
              currentQueueData.get_ticket_pending === 0 ||
              !user.workplace ||
              nextTicketToProcessButtonDisabled,
          }"
          @click="getNextFreeTicketToProcess"
        >
          Вызвать следующего
        </button>
      </div>
    </div>
    <div class="row">
      <div class="col-6">
        <h3 class="my-3">Обслуживаются на Вашем рабочем месте</h3>
        <TicketsInProcess
          :ticket-list="processingList"
          @finishTicketProcess="finishTicketProcess"
        />
      </div>
      <div class="col-6">
        <h3 class="my-3">Список выданных талонов</h3>
        <TicketTable :ticket-list="orderedMainList" />
      </div>
    </div>
  </div>
</template>

<script>
import NavigationLayout from "@/components/layouts/NavigationLayout.vue"
import getQueueAPIInstance from "@/api/electronic_queue/queueAPI.js"
import getTicketAPIInstance from "@/api/electronic_queue/ticketAPI.js"
import { mapGetters } from "vuex"

import TicketTable from "@/components/electronic_queue/user/components/TicketTable.vue"
import QueueInfo from "@/components/electronic_queue/user/components/QueueInfo.vue"
import TicketsInProcess from "@/components/electronic_queue/user/components/TicketsInProcess.vue"

export default {
  name: "QueueProcessingView",
  components: { NavigationLayout, TicketTable, QueueInfo, TicketsInProcess },
  data() {
    return {
      currentQueueData: {
        queue_name: "",
        queue_liter: "",
      },
      mainItemList: { results: [], count: null, next: null, previous: null },
      mainItemAPIInstance: getTicketAPIInstance(),
      queueAPIInstance: getQueueAPIInstance(),
      searchForm: Object.assign({}, getTicketAPIInstance().searchObj),
      currentTime: new Date(),
      states: { 0: "В ожидании", 1: "В обработке", 2: "Обработан" },
      nextTicketToProcessButtonDisabled: false,
      timeInterval: null,
      queueInterval: null,
      titleFlashInterval: null,
      originalTitle: "",
      audioContext: null,
    }
  },
  async created() {
    this.originalTitle = document.title
    window.addEventListener("focus", this.stopTitleFlash)
    document.addEventListener("visibilitychange", this.onVisibilityChange)
    this.unlockAudio = () => {
      try {
        if (!this.audioContext) {
          this.audioContext = new (window.AudioContext ||
            window.webkitAudioContext)()
        }
        if (this.audioContext.state === "suspended") {
          this.audioContext.resume()
        }
      } catch (e) {}
    }
    window.addEventListener("click", this.unlockAudio, { once: true })
    window.addEventListener("keydown", this.unlockAudio, { once: true })
    window.addEventListener("touchstart", this.unlockAudio, { once: true })

    this.timeInterval = setInterval(() => {
      this.currentTime = new Date()
    }, 1000)

    this.queueInterval = setInterval(async () => {
      let currentTicketCountBefore = undefined
      if (this.currentQueueData.get_ticket_pending) {
        currentTicketCountBefore = this.currentQueueData.get_ticket_pending
      }
      await this.loadData(this.$route.params.id)
      const currentTicketCountAfter = this.currentQueueData.get_ticket_pending
      if (
        currentTicketCountBefore &&
        currentTicketCountBefore < currentTicketCountAfter
      ) {
        this.flashTitle("🔔 Новый талон!")
      }
    }, 3000)

    this.$watch(
      () => this.$route.params.id,
      async (newId, oldId) => {
        await this.loadData(this.$route.params.id)
      },
    )
    await this.loadData(this.$route.params.id)
  },
  unmounted() {
    clearInterval(this.timeInterval)
    clearInterval(this.queueInterval)
    this.stopTitleFlash()
    window.removeEventListener("focus", this.stopTitleFlash)
    document.removeEventListener("visibilitychange", this.onVisibilityChange)
    window.removeEventListener("click", this.unlockAudio)
    window.removeEventListener("keydown", this.unlockAudio)
    window.removeEventListener("touchstart", this.unlockAudio)
    document.title = this.originalTitle
    if (this.audioContext) {
      this.audioContext.close()
      this.audioContext = null
    }
  },
  methods: {
    async loadData(queueId) {
      if (queueId) {
        try {
          const resQueue = await this.queueAPIInstance.getItemData(queueId)
          this.currentQueueData = resQueue.data
          this.mainItemAPIInstance.searchObj.queue = queueId
          this.mainItemAPIInstance.searchObj.limit = 1000000
          const res = await this.mainItemAPIInstance.getItemsList()
          this.mainItemList = await res.data
        } catch (error) {
        } finally {
          this.isLoading = false
        }
      }
    },
    async getNextFreeTicketToProcess() {
      this.nextTicketToProcessButtonDisabled = true
      try {
        await this.queueAPIInstance.getNextTicketToProcess(
          this.currentQueueData.id,
        )
        await this.loadData(this.$route.params.id)
      } catch (error) {
      } finally {
        this.nextTicketToProcessButtonDisabled = false
      }
    },
    async finishTicketProcess(ticketData) {
      try {
        await this.mainItemAPIInstance.updateItem({
          ...ticketData,
          ticket_state: 2,
        })
        await this.loadData(this.$route.params.id)
      } catch (error) {
      } finally {
      }
    },
    flashTitle(flashText) {
      this.stopTitleFlash()
      this.playNotificationSound()
      let toggle = false
      this.titleFlashInterval = setInterval(() => {
        document.title = toggle ? flashText : this.originalTitle
        toggle = !toggle
      }, 1000)
    },
    playNotificationSound() {
      try {
        if (!this.audioContext) {
          this.audioContext = new (window.AudioContext ||
            window.webkitAudioContext)()
        }
        const ctx = this.audioContext
        if (ctx.state === "suspended") {
          ctx.resume()
        }
        const startAt = ctx.currentTime + 0.02
        const playBeep = (freq, start, duration) => {
          const osc = ctx.createOscillator()
          const gain = ctx.createGain()
          osc.type = "sine"
          osc.frequency.value = freq
          gain.gain.setValueAtTime(0, startAt + start)
          gain.gain.linearRampToValueAtTime(0.3, startAt + start + 0.02)
          gain.gain.linearRampToValueAtTime(0, startAt + start + duration)
          osc.connect(gain)
          gain.connect(ctx.destination)
          osc.start(startAt + start)
          osc.stop(startAt + start + duration)
        }
        playBeep(880, 0, 0.15)
        playBeep(1175, 0.18, 0.25)
      } catch (error) {
        console.warn("Не удалось воспроизвести звук уведомления:", error)
      }
    },
    stopTitleFlash() {
      if (this.titleFlashInterval) {
        clearInterval(this.titleFlashInterval)
        this.titleFlashInterval = null
      }
      document.title = this.originalTitle
    },
    onVisibilityChange() {
      if (!document.hidden) {
        this.stopTitleFlash()
      }
    },
  },
  computed: {
    orderedMainList() {
      return this.mainItemList.results.sort(
        (a, b) => a.ticket_state - b.ticket_state,
      )
    },
    ...mapGetters({
      user: "auth/getUser",
    }),
    processingList() {
      return this.mainItemList.results.filter(
        (ticket) =>
          ticket.ticket_state === 1 && ticket.operator === this.user.id,
      )
    },
  },
}
</script>

<style scoped></style>
