<script setup lang="ts">
// Congratulations card for a player whose team finished in a paid place. Sits in
// the same spot as SpoilerBanner, and only shows once the admin marks the season
// Completed — until then places can still move. Never shows while Spoiler
// Protection is hiding results. Renders nothing otherwise.
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import BaseCard from './base/BaseCard.vue'
import { useSpoilerStore } from '../stores/spoiler'
import { useSeasonStore } from '../stores/season'
import { ordinal } from '../utils/place'

const props = defineProps<{
  rank: number | null
  tied: boolean
  inMoney: boolean // the team's place earns a payout
}>()

const route = useRoute()
const spoiler = useSpoilerStore()
const seasonStore = useSeasonStore()

const season = computed(
  () => seasonStore.seasons.find((s) => s.id === seasonStore.selectedSeasonId) ?? null,
)

// The winning place to celebrate, or null to show nothing.
const place = computed<number | null>(() => {
  // DEV-ONLY preview: add ?winner=1 (or 2, 3…) to the URL with `npm run dev`.
  // Stripped from production builds, like the dashboard's ?mock flag.
  if (import.meta.env.DEV && Number(route.query.winner) > 0) return Number(route.query.winner)

  const protectedNow = spoiler.capFor(seasonStore.selectedSeasonId) !== null
  if (season.value?.status !== 'completed' || protectedNow || !props.inMoney) return null
  return props.rank
})

const title = computed(() =>
  place.value === 1 && !props.tied
    ? 'Congratulations, you won the league!'
    : "Congratulations, you're a winner!",
)

// Confetti that falls through the card a few times, then stops. Randomized once
// at mount, in even lanes so the pieces don't clump.
const COLORS = [
  'var(--color-survivor-sand)',
  'var(--color-survivor-fire)',
  'var(--color-survivor-torch)',
  'var(--color-chart-gain)',
]
const rand = (min: number, max: number) => min + Math.random() * (max - min)
const confetti = Array.from({ length: 24 }, (_, i) => ({
  left: `${((i + rand(0.1, 0.9)) / 24) * 100}%`,
  backgroundColor: COLORS[i % COLORS.length],
  animationDuration: `${rand(2.2, 3.8).toFixed(2)}s`,
  animationDelay: `${rand(0, 1.8).toFixed(2)}s`,
}))
</script>

<template>
  <BaseCard
    v-if="place !== null"
    padding="sm"
    class="relative overflow-hidden border-survivor-sand! bg-survivor-sand/15!"
  >
    <div class="pointer-events-none absolute inset-0" aria-hidden="true">
      <span v-for="(piece, i) in confetti" :key="i" class="confetti" :style="piece"></span>
    </div>
    <div class="relative flex items-center gap-4">
      <div
        class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-survivor-sand text-survivor-ember"
      >
        <i class="fa-solid fa-trophy text-xl"></i>
      </div>
      <div class="min-w-0 flex-1">
        <p class="text-lg font-bold text-text-default">{{ title }}</p>
        <p class="text-sm text-text-default">
          Your team {{ tied ? 'tied for' : 'finished' }} <strong>{{ ordinal(place) }}</strong> in
          {{ season?.name ?? 'the league' }} and ended the season in the money. Well played!
        </p>
      </div>
    </div>
  </BaseCard>
</template>

<style scoped>
.confetti {
  position: absolute;
  top: 0;
  width: 6px;
  height: 10px;
  border-radius: 1px;
  opacity: 0;
  animation: confetti-fall linear 3;
}
/* Animating `top` (not a translate %) lets the fall span the card's height. */
@keyframes confetti-fall {
  0% {
    top: -12px;
    opacity: 0.9;
    transform: rotate(0deg);
  }
  80% {
    opacity: 0.9;
  }
  100% {
    top: 100%;
    opacity: 0;
    transform: rotate(540deg);
  }
}
@media (prefers-reduced-motion: reduce) {
  .confetti {
    display: none;
  }
}
</style>
