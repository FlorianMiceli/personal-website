<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import logo from '@/assets/patate/logo.png'

// Lien de partage Tailscale du Mac (accès limité à Patate Streaming par les règles d'accès).
const TAILSCALE_INVITE = 'https://login.tailscale.com/admin/invite/w3XrYV3oU7fwktXZKy7t11'
const SITE = 'https://patatestreaming.florianmiceli.dev'

const features = [
    'Jusqu’au 1080p, meilleure version disponible : Blu-ray quand elle existe',
    'En VF, VOSTFR ou VO',
    'Qualité réglable comme sur YouTube si besoin',
    'Sous-titres français et anglais : récupérés automatiquement, ou traduits par IA s’il n’en existe pas',
    'Profils persos : reprends où tu t’étais arrêté, sur n’importe quel appareil',
    '100 % gratuit hihi',
]

type Device = 'iphone' | 'android' | 'pc' | 'mac'

const devices: { id: Device; label: string }[] = [
    { id: 'iphone', label: 'iPhone' },
    { id: 'android', label: 'Android' },
    { id: 'pc', label: 'PC' },
    { id: 'mac', label: 'Mac' },
]

const guide: Record<Device, {
    tailscale: { url: string; store: string }
    turnOn: string
    browser: string
}> = {
    iphone: {
        tailscale: { url: 'https://apps.apple.com/app/tailscale/id1470499037', store: 'App Store' },
        turnOn: 'Ouvre l’appli Tailscale et active l’interrupteur. La première fois, l’iPhone demande d’ajouter une configuration VPN : accepte.',
        browser: 'Ouvre ce lien dans Safari :',
    },
    android: {
        tailscale: { url: 'https://play.google.com/store/apps/details?id=com.tailscale.ipn', store: 'Google Play' },
        turnOn: 'Ouvre l’appli Tailscale et appuie sur « Connect ». La première fois, Android demande d’autoriser un VPN : accepte.',
        browser: 'Ouvre ce lien dans Chrome :',
    },
    pc: {
        tailscale: { url: 'https://tailscale.com/download/windows', store: 'le site de Tailscale' },
        turnOn: 'Clique sur l’icône Tailscale près de l’horloge (en bas à droite, parfois cachée sous la flèche ^), puis « Connect ».',
        browser: 'Ouvre ce lien dans Chrome ou Edge (évite Firefox, qui lit mal certaines vidéos) :',
    },
    mac: {
        tailscale: { url: 'https://apps.apple.com/app/tailscale/id1475387142', store: 'App Store' },
        turnOn: 'Clique sur l’icône Tailscale dans la barre des menus (en haut à droite), puis « Connect ». La première fois, accepte la configuration VPN.',
        browser: 'Ouvre ce lien dans Safari ou Chrome (évite Firefox, qui lit mal certaines vidéos) :',
    },
}

const device = ref<Device>('iphone')
const g = computed(() => guide[device.value])

onMounted(() => {
    const ua = navigator.userAgent
    if (/iPhone|iPad|iPod/.test(ua)) device.value = 'iphone'
    else if (/Android/.test(ua)) device.value = 'android'
    else if (/Macintosh/.test(ua)) device.value = navigator.maxTouchPoints > 1 ? 'iphone' : 'mac'
    else device.value = 'pc'
})

const copied = ref(false)
async function copySite() {
    try {
        await navigator.clipboard.writeText(SITE)
        copied.value = true
        setTimeout(() => (copied.value = false), 1500)
    } catch { /* presse-papiers indisponible : l'adresse reste lisible */ }
}
</script>

<template>
    <main class="relative z-10 mx-auto w-full max-w-2xl px-4 pb-24 pt-24 text-zinc-200 sm:pt-28">
        <!-- En-tête -->
        <header class="flex items-start gap-4">
            <img :src="logo" alt="" class="h-16 w-16 shrink-0 rounded-full bg-[#fff8ee] p-1 sm:h-20 sm:w-20" />
            <div>
                <h1 class="text-3xl font-bold text-white sm:text-4xl">Patate Streaming</h1>
                <p class="mt-1 text-zinc-400">Absolument tous les films et séries, partout. Pour tous mes copains ❤️</p>
            </div>
        </header>

        <!-- Qualités du service -->
        <ul class="mt-8 grid gap-2 rounded-2xl border border-white/15 bg-white/[0.04] p-5 sm:grid-cols-2 sm:p-6">
            <li v-for="f in features" :key="f" class="flex gap-2.5 text-sm">
                <span class="mt-0.5 shrink-0 text-patate" aria-hidden="true">✓</span>
                <span>{{ f }}</span>
            </li>
        </ul>

        <h2 class="mt-12 text-2xl font-bold text-white">Guide d’installation rapide</h2>

        <!-- Sélecteur d'appareil -->
        <section class="mt-5">
            <p class="mb-3 text-sm text-zinc-400">Tu es sur :</p>
            <div class="grid grid-cols-4 gap-1 rounded-xl border border-white/15 bg-white/[0.06] p-1" role="tablist">
                <button v-for="d in devices" :key="d.id" role="tab" :aria-selected="device === d.id"
                    @click="device = d.id"
                    class="rounded-lg py-2.5 text-sm font-medium transition-colors"
                    :class="device === d.id ? 'bg-patate text-zinc-950' : 'text-zinc-300 hover:bg-white/10'">
                    {{ d.label }}
                </button>
            </div>
        </section>

        <!-- Tuto -->
        <ol class="mt-10 space-y-4">
            <li class="step">
                <span class="num">1</span>
                <div>
                    <h2>Installe Tailscale et rejoins mon réseau</h2>
                    <p>Tailscale ouvre un passage privé entre ton appareil et mon serveur : sans lui, Patate Streaming ne s’affiche pas. Petite appli, légère, qui ne consomme presque rien.</p>
                    <a :href="g.tailscale.url" target="_blank" rel="noopener" class="btn">Télécharger Tailscale ({{ g.tailscale.store }})</a>
                    <p class="mt-4">Crée ton compte (Google, Apple ou Microsoft, c’est le plus simple), puis ouvre ce lien avec le même compte et accepte l’invitation :</p>
                    <a :href="TAILSCALE_INVITE" target="_blank" rel="noopener" class="btn">Accepter l’invitation</a>
                </div>
            </li>

            <li class="step">
                <span class="num">2</span>
                <div>
                    <h2>Active Tailscale</h2>
                    <p>{{ g.turnOn }}</p>
                    <p class="hint"><strong class="text-zinc-200">Tailscale doit être activé à chaque fois</strong> que tu veux regarder ou demander quelque chose. Le reste du temps, tu peux l’éteindre.</p>
                </div>
            </li>

            <li class="step">
                <span class="num">3</span>
                <div>
                    <h2>Ouvre Patate Streaming</h2>
                    <p>{{ g.browser }}</p>
                    <div class="mt-3 flex items-center gap-2">
                        <a :href="SITE" target="_blank" rel="noopener"
                            class="min-w-0 flex-1 break-all rounded-lg border border-white/15 bg-black/30 px-3 py-2 font-mono text-sm text-patate hover:border-patate">
                            {{ SITE.replace('https://', '') }}
                        </a>
                        <button @click="copySite" class="shrink-0 rounded-lg border border-white/15 px-3 py-2 text-sm hover:bg-white/10">
                            {{ copied ? 'Copié' : 'Copier' }}
                        </button>
                    </div>
                    <p class="hint">Connecte-toi avec l’identifiant et le mot de passe que je t’ai donnés.</p>
                </div>
            </li>
        </ol>

        <!-- Demandes -->
        <section class="mt-12 rounded-2xl border border-patate/40 bg-patate/[0.07] p-5 sm:p-6">
            <h2 class="text-xl font-semibold text-white">Il manque un film ou une série ?</h2>
            <p class="mt-2">Patate Streaming a un espace de demande de films et séries (menu ☰ → « Demander un film ou une série ») : tu n’as qu’à y faire une demande. Ça se télécharge tout seul et apparaît dans Patate Streaming.</p>
            <p class="mt-2">La seule limite, c’est le stockage de mon Mac : demande ce que tu vas vraiment regarder stp 🙂 (j’achète plus de stockage très vite).</p>
            <p class="hint">Certains contenus sont plus longs à télécharger que d’autres, mais dans 95 % des cas c’est fait en moins d’une heure. La plupart du temps, c’est bon en 10 minutes.</p>
        </section>
    </main>
</template>

<style scoped>
.step {
    @apply flex gap-4 rounded-2xl border border-white/15 bg-white/[0.04] p-5 backdrop-blur-sm sm:p-6;
}
.num {
    @apply flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-patate text-sm font-bold text-zinc-950;
}
.step > div {
    @apply min-w-0 flex-1;
}
.step h2 {
    @apply text-lg font-semibold text-white;
}
.step h2 + p {
    @apply mt-1;
}
.btn {
    @apply mt-4 inline-block rounded-lg bg-patate px-4 py-2.5 text-sm font-semibold text-zinc-950 transition-opacity hover:opacity-90;
}
.hint {
    @apply mt-3 text-sm text-zinc-400;
}
</style>
