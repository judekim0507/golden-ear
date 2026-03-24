<script lang="ts">
	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';

	type Phase = 'intro' | 'test' | 'reveal' | 'results';

	// ─── Track Configuration ──────────────────────────────
	const TRACKS = [
		{
			name: 'Round 1 — Easy',
			low: '/audio/track1-96.mp3',
			high: '/audio/track1-320.mp3',
			lowLabel: '96 kbps',
			highLabel: '320 kbps'
		},
		{
			name: 'Round 2',
			low: '/audio/track1-128.mp3',
			high: '/audio/track1-320.mp3',
			lowLabel: '128 kbps',
			highLabel: '320 kbps'
		},
		{
			name: 'Round 3',
			low: '/audio/track1-128.mp3',
			high: '/audio/track1-256.mp3',
			lowLabel: '128 kbps',
			highLabel: '256 kbps'
		},
		{
			name: 'Round 4',
			low: '/audio/track1-192.mp3',
			high: '/audio/track1-320.mp3',
			lowLabel: '192 kbps',
			highLabel: '320 kbps'
		},
		{
			name: 'Round 5 — Hard',
			low: '/audio/track1-256.mp3',
			high: '/audio/track1-320.mp3',
			lowLabel: '256 kbps',
			highLabel: '320 kbps'
		}
	];

	// ─── State ────────────────────────────────────────────
	let phase = $state<Phase>('intro');
	let round = $state(0);
	let score = $state(0);
	let results = $state<
		{ correct: boolean; track: string; labelLow: string; labelHigh: string }[]
	>([]);
	let selectedSample = $state<'a' | 'b' | null>(null);
	let playing = $state<'a' | 'b' | null>(null);
	let progressA = $state(0);
	let progressB = $state(0);

	let audioA: HTMLAudioElement;
	let audioB: HTMLAudioElement;
	let raf: number;

	interface Assignment {
		a: string;
		b: string;
		highIs: 'a' | 'b';
		labelA: string;
		labelB: string;
		trackName: string;
	}

	let assignments = $state<Assignment[]>([]);

	// ─── Derived ──────────────────────────────────────────
	let current = $derived(assignments[round]);
	let total = $derived(TRACKS.length);

	// Play button ring
	const R = 36;
	const C = 2 * Math.PI * R;

	// Score ring
	const R_SCORE = 62;
	const C_SCORE = 2 * Math.PI * R_SCORE;
	let scoreRingOffset = $state(C_SCORE);

	// ─── Functions ────────────────────────────────────────
	function begin() {
		assignments = TRACKS.map((t) => {
			const flip = Math.random() > 0.5;
			return {
				a: flip ? t.high : t.low,
				b: flip ? t.low : t.high,
				highIs: (flip ? 'a' : 'b') as 'a' | 'b',
				labelA: flip ? t.highLabel : t.lowLabel,
				labelB: flip ? t.lowLabel : t.highLabel,
				trackName: t.name
			};
		});
		round = 0;
		score = 0;
		results = [];
		selectedSample = null;
		scoreRingOffset = C_SCORE;
		phase = 'test';
	}

	function togglePlay(s: 'a' | 'b') {
		if (phase === 'reveal' || !current) return;

		if (playing === s) {
			(s === 'a' ? audioA : audioB).pause();
			playing = null;
			return;
		}

		stop();
		const audio = s === 'a' ? audioA : audioB;
		audio.src = s === 'a' ? current.a : current.b;
		audio.currentTime = 0;
		audio.play().catch(() => {});
		playing = s;
	}

	function stop() {
		audioA?.pause();
		audioB?.pause();
		if (audioA) audioA.currentTime = 0;
		if (audioB) audioB.currentTime = 0;
		playing = null;
		progressA = 0;
		progressB = 0;
	}

	function choose(s: 'a' | 'b') {
		if (selectedSample) return;
		selectedSample = s;
		stop();

		const ok = s === current.highIs;
		if (ok) score++;
		const trackConfig = TRACKS[round];
		results = [
			...results,
			{
				correct: ok,
				track: current.trackName,
				labelLow: trackConfig.lowLabel,
				labelHigh: trackConfig.highLabel
			}
		];
		phase = 'reveal';

		setTimeout(() => {
			if (round < total - 1) {
				round++;
				selectedSample = null;
				phase = 'test';
			} else {
				phase = 'results';
			}
		}, 2000);
	}

	function restart() {
		stop();
		scoreRingOffset = C_SCORE;
		phase = 'intro';
	}

	let shared = $state(false);

	async function generateImage(): Promise<Blob> {
		await document.fonts.ready;

		const W = 1080,
			H = 1080;
		const canvas = document.createElement('canvas');
		canvas.width = W;
		canvas.height = H;
		const ctx = canvas.getContext('2d')!;
		const cx = W / 2;

		// Background
		ctx.fillStyle = '#fafaf9';
		ctx.fillRect(0, 0, W, H);

		// Waveform decoration
		const barHeights = [14, 22, 30, 40, 30, 22, 14];
		const barW = 4,
			barGap = 7;
		const barsW = barHeights.length * barW + (barHeights.length - 1) * barGap;
		ctx.fillStyle = 'rgba(184, 150, 92, 0.3)';
		barHeights.forEach((bh, i) => {
			const x = cx - barsW / 2 + i * (barW + barGap);
			const y = 300 - bh / 2;
			ctx.beginPath();
			ctx.roundRect(x, y, barW, bh, barW / 2);
			ctx.fill();
		});

		ctx.textAlign = 'center';
		ctx.textBaseline = 'middle';

		// Title
		ctx.fillStyle = '#1c1917';
		ctx.font = '52px "Instrument Serif"';
		ctx.fillText('Golden Ear', cx, 375);

		// Score
		ctx.font = '120px "Instrument Serif"';
		ctx.fillText(`${score}`, cx, 495);

		// "of X"
		ctx.fillStyle = 'rgba(28,25,23,0.2)';
		ctx.font = '500 20px "Overused Grotesk"';
		ctx.fillText(`of ${total}`, cx, 560);

		// Label
		ctx.fillStyle = '#b8965c';
		ctx.font = 'italic 36px "Instrument Serif"';
		ctx.fillText(scoreLabel(score, total), cx, 635);

		// Result dots
		const dotR = 8,
			dotSpacing = 36;
		const dotsW = (results.length - 1) * dotSpacing;
		results.forEach((r, i) => {
			const x = cx - dotsW / 2 + i * dotSpacing;
			ctx.beginPath();
			ctx.arc(x, 710, dotR, 0, Math.PI * 2);
			ctx.fillStyle = r.correct ? '#b8965c' : 'rgba(28,25,23,0.08)';
			ctx.fill();
		});

		// URL
		ctx.fillStyle = 'rgba(28,25,23,0.2)';
		ctx.font = '500 17px "Overused Grotesk"';
		ctx.fillText('golden-ear.judekim.com', cx, 800);

		return new Promise((resolve) => {
			canvas.toBlob((blob) => resolve(blob!), 'image/png');
		});
	}

	async function share() {
		const blob = await generateImage();
		const file = new File([blob], 'golden-ear-results.png', { type: 'image/png' });
		const text = `Golden Ear 🎧 ${score}/${total}\ngolden-ear.judekim.com`;

		if (navigator.share && navigator.canShare?.({ files: [file] })) {
			try {
				await navigator.share({ text, files: [file] });
				return;
			} catch {}
		}

		// Fallback: download
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = 'golden-ear-results.png';
		a.click();
		URL.revokeObjectURL(url);
		shared = true;
		setTimeout(() => (shared = false), 2000);
	}

	function scoreLabel(s: number, t: number) {
		const p = s / t;
		if (p >= 0.8) return 'Golden Ears';
		if (p >= 0.6) return 'Silver Ears';
		if (p >= 0.4) return 'Keen Listener';
		return 'Keep Listening';
	}

	function scoreDesc(s: number, t: number) {
		const p = s / t;
		if (p >= 0.8)
			return 'Exceptional. You distinguish subtle quality differences with remarkable precision.';
		if (p >= 0.6)
			return 'Impressive. Your ears are well-trained and catch most quality differences.';
		if (p >= 0.4)
			return 'Not bad. You have a decent ear for audio quality with room to grow.';
		return 'Audio quality differences can be subtle. Try better headphones and a quiet room.';
	}

	function tick() {
		if (audioA && !audioA.paused && audioA.duration) {
			progressA = audioA.currentTime / audioA.duration;
		}
		if (audioB && !audioB.paused && audioB.duration) {
			progressB = audioB.currentTime / audioB.duration;
		}
		raf = requestAnimationFrame(tick);
	}

	// Animate score ring when results appear
	$effect(() => {
		if (phase === 'results') {
			setTimeout(() => {
				scoreRingOffset = C_SCORE * (1 - score / total);
			}, 400);
		}
	});

	onMount(() => {
		audioA = new Audio();
		audioB = new Audio();
		audioA.addEventListener('ended', () => {
			playing = null;
			progressA = 0;
		});
		audioB.addEventListener('ended', () => {
			playing = null;
			progressB = 0;
		});
		raf = requestAnimationFrame(tick);
		return () => {
			cancelAnimationFrame(raf);
			audioA?.pause();
			audioB?.pause();
		};
	});
</script>

<!-- ─── INTRO ──────────────────────────────────────────── -->
{#if phase === 'intro'}
	<section
		class="fixed inset-0 flex flex-col items-center justify-center px-6"
		out:fade={{ duration: 300 }}
	>
		<!-- Waveform decoration -->
		<div class="stagger mb-10 flex h-8 items-center gap-[3px]" style="animation-delay: 0s">
			{#each [35, 55, 75, 100, 75, 55, 35] as h, i}
				<div
					class="w-[2px] rounded-full bg-gold/40"
					style="height: {h}%; animation: breathe 2.5s ease-in-out {i * 0.2}s infinite"
				></div>
			{/each}
		</div>

		<h1
			class="stagger font-display text-center text-6xl tracking-tight sm:text-7xl md:text-8xl"
			style="animation-delay: 0.15s"
		>
			Golden Ear
		</h1>

		<p
			class="stagger mt-5 text-center text-[17px] font-light text-stone-400"
			style="animation-delay: 0.3s"
		>
			Can you hear the difference?
		</p>

		<p
			class="stagger mt-6 max-w-xs text-center text-[14px] leading-relaxed text-stone-400/70"
			style="animation-delay: 0.45s"
		>
			Listen to two versions of the same track<br />and pick the one with higher audio quality.
		</p>

		<button
			class="btn stagger mt-14 px-10 py-3.5 text-[16px] font-medium text-stone-600"
			style="animation-delay: 0.6s"
			onclick={begin}
		>
			Begin Test
		</button>

		<p
			class="stagger mt-20 text-[12px] tracking-[0.12em] text-stone-300 uppercase"
			style="animation-delay: 0.8s"
		>
			Best with headphones
		</p>
	</section>
{/if}

<!-- ─── TEST / REVEAL ──────────────────────────────────── -->
{#if phase === 'test' || phase === 'reveal'}
	<section
		class="fixed inset-0 flex flex-col items-center px-6"
		in:fade={{ duration: 500, delay: 350 }}
		out:fade={{ duration: 300 }}
	>
		<!-- Progress -->
		<div class="w-full max-w-md pt-14 sm:pt-20">
			<div class="mb-3 flex items-baseline justify-between">
				<span class="text-[12px] font-medium tracking-[0.08em] text-stone-400 uppercase"
					>Round {round + 1}</span
				>
				<span class="text-[12px] text-stone-300">{round + 1} / {total}</span>
			</div>
			<div class="h-[2px] overflow-hidden rounded-full bg-stone-200/80">
				<div
					class="h-full rounded-full bg-gold/50 transition-all duration-700 ease-out"
					style="width: {((round + (phase === 'reveal' ? 1 : 0)) / total) * 100}%"
				></div>
			</div>
		</div>

		<!-- Samples -->
		<div class="flex w-full max-w-lg flex-1 flex-col items-center justify-center">
			{#key round}
				<div class="flex w-full flex-col items-center" in:fade={{ duration: 400 }}>
					<p class="mb-14 text-[14px] tracking-wide text-stone-400">Which sounds better?</p>

					<div class="flex items-center justify-center gap-20 sm:gap-28">
						<!-- Sample A -->
						<div class="flex flex-col items-center gap-5">
							<span
								class="font-display text-[22px] italic transition-colors duration-300 {phase === 'reveal' && current?.highIs === 'a' ? 'text-gold' : 'text-stone-300'}"
								>A</span
							>

							<button
								class="btn-play relative h-20 w-20"
								onclick={() => togglePlay('a')}
								aria-label={playing === 'a' ? 'Pause Sample A' : 'Play Sample A'}
							>
								{#if playing === 'a'}
									<div
										class="pulse-ring absolute inset-[-4px] rounded-full border border-gold/25"
									></div>
								{/if}

								<svg
									viewBox="0 0 80 80"
									class="pointer-events-none absolute inset-0 h-full w-full"
									fill="none"
								>
									<circle
										cx="40"
										cy="40"
										r={R}
										stroke="rgba(0,0,0,0.05)"
										stroke-width="2"
									/>
									{#if progressA > 0}
										<circle
											cx="40"
											cy="40"
											r={R}
											stroke="#b8965c"
											stroke-width="2.5"
											stroke-dasharray={C}
											stroke-dashoffset={C * (1 - progressA)}
											stroke-linecap="round"
											transform="rotate(-90 40 40)"
										/>
									{/if}
								</svg>

								<div
									class="absolute inset-0 flex items-center justify-center text-stone-500"
								>
									{#if playing === 'a'}
										<svg
											width="16"
											height="16"
											viewBox="0 0 16 16"
											fill="currentColor"
										>
											<rect x="3" y="2.5" width="3.5" height="11" rx="1.25" />
											<rect
												x="9.5"
												y="2.5"
												width="3.5"
												height="11"
												rx="1.25"
											/>
										</svg>
									{:else}
										<svg
											width="16"
											height="16"
											viewBox="0 0 16 16"
											fill="currentColor"
										>
											<path d="M5.5 2L13.5 8L5.5 14V2Z" />
										</svg>
									{/if}
								</div>
							</button>
						</div>

						<!-- Sample B -->
						<div class="flex flex-col items-center gap-5">
							<span
								class="font-display text-[22px] italic transition-colors duration-300 {phase === 'reveal' && current?.highIs === 'b' ? 'text-gold' : 'text-stone-300'}"
								>B</span
							>

							<button
								class="btn-play relative h-20 w-20"
								onclick={() => togglePlay('b')}
								aria-label={playing === 'b' ? 'Pause Sample B' : 'Play Sample B'}
							>
								{#if playing === 'b'}
									<div
										class="pulse-ring absolute inset-[-4px] rounded-full border border-gold/25"
									></div>
								{/if}

								<svg
									viewBox="0 0 80 80"
									class="pointer-events-none absolute inset-0 h-full w-full"
									fill="none"
								>
									<circle
										cx="40"
										cy="40"
										r={R}
										stroke="rgba(0,0,0,0.05)"
										stroke-width="2"
									/>
									{#if progressB > 0}
										<circle
											cx="40"
											cy="40"
											r={R}
											stroke="#b8965c"
											stroke-width="2.5"
											stroke-dasharray={C}
											stroke-dashoffset={C * (1 - progressB)}
											stroke-linecap="round"
											transform="rotate(-90 40 40)"
										/>
									{/if}
								</svg>

								<div
									class="absolute inset-0 flex items-center justify-center text-stone-500"
								>
									{#if playing === 'b'}
										<svg
											width="16"
											height="16"
											viewBox="0 0 16 16"
											fill="currentColor"
										>
											<rect x="3" y="2.5" width="3.5" height="11" rx="1.25" />
											<rect
												x="9.5"
												y="2.5"
												width="3.5"
												height="11"
												rx="1.25"
											/>
										</svg>
									{:else}
										<svg
											width="16"
											height="16"
											viewBox="0 0 16 16"
											fill="currentColor"
										>
											<path d="M5.5 2L13.5 8L5.5 14V2Z" />
										</svg>
									{/if}
								</div>
							</button>
						</div>
					</div>

					<!-- Choose / Reveal -->
					<div class="mt-14 flex min-h-[60px] flex-col items-center justify-center">
						{#if phase === 'test'}
							<div class="flex gap-4">
								<button
									class="btn px-7 py-2.5 text-[14px] font-medium text-stone-500"
									onclick={() => choose('a')}
								>
									A is better
								</button>
								<button
									class="btn px-7 py-2.5 text-[14px] font-medium text-stone-500"
									onclick={() => choose('b')}
								>
									B is better
								</button>
							</div>
						{:else if phase === 'reveal' && current}
							<div class="text-center" in:fade={{ duration: 300 }}>
								{#if results[results.length - 1]?.correct}
									<p class="text-[15px] font-medium tracking-wide text-gold">
										Correct
									</p>
								{:else}
									<p class="text-[15px] text-stone-400">
										The higher quality was Sample {current.highIs.toUpperCase()}
									</p>
								{/if}
								<p class="mt-2 text-[12px] text-stone-300">
									A: {current.labelA}&ensp;&middot;&ensp;B: {current.labelB}
								</p>
							</div>
						{/if}
					</div>
				</div>
			{/key}
		</div>

		<!-- Track name -->
		<div class="pb-10 sm:pb-14">
			<p class="text-[12px] text-stone-300/60">{current?.trackName ?? ''}</p>
		</div>
	</section>
{/if}

<!-- ─── RESULTS ────────────────────────────────────────── -->
{#if phase === 'results'}
	<section
		class="fixed inset-0 flex flex-col items-center justify-center overflow-y-auto px-6"
		out:fade={{ duration: 300 }}
	>
		<div class="flex flex-col items-center py-16 text-center">
			<!-- Score Ring -->
			<div class="stagger relative h-36 w-36" style="animation-delay: 0.1s">
				<svg viewBox="0 0 144 144" class="h-full w-full">
					<circle
						cx="72"
						cy="72"
						r={R_SCORE}
						fill="none"
						stroke="rgba(0,0,0,0.04)"
						stroke-width="3"
					/>
					<circle
						cx="72"
						cy="72"
						r={R_SCORE}
						fill="none"
						stroke="#b8965c"
						stroke-width="3"
						stroke-dasharray={C_SCORE}
						stroke-dashoffset={scoreRingOffset}
						stroke-linecap="round"
						transform="rotate(-90 72 72)"
						style="transition: stroke-dashoffset 1.2s var(--ease-bounce)"
					/>
				</svg>
				<div class="absolute inset-0 flex flex-col items-center justify-center">
					<span class="font-display text-[42px] tracking-tight">{score}</span>
					<span class="-mt-1 text-[12px] text-stone-300">of {total}</span>
				</div>
			</div>

			<!-- Label -->
			<h2
				class="stagger mt-6 font-display text-3xl italic text-gold sm:text-4xl"
				style="animation-delay: 0.25s"
			>
				{scoreLabel(score, total)}
			</h2>

			<!-- Description -->
			<p
				class="stagger mx-auto mt-4 max-w-sm text-[14px] leading-relaxed text-stone-400"
				style="animation-delay: 0.4s"
			>
				{scoreDesc(score, total)}
			</p>

			<!-- Round Breakdown Card -->
			<div
				class="card stagger mt-10 w-full max-w-xs overflow-hidden"
				style="animation-delay: 0.55s"
			>
				{#each results as r, i}
					<div
						class="flex items-center px-5 py-3 {i < results.length - 1 ? 'border-b border-stone-200/50' : ''}"
					>
						<span class="w-5 text-[12px] font-medium text-stone-300">{i + 1}</span>
						<span class="flex-1 text-center text-[12px] text-stone-400"
							>{r.labelLow} vs {r.labelHigh}</span
						>
						{#if r.correct}
							<svg
								width="14"
								height="14"
								viewBox="0 0 14 14"
								fill="none"
								class="text-gold"
							>
								<path
									d="M2.5 7L5.5 10L11.5 4"
									stroke="currentColor"
									stroke-width="1.5"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						{:else}
							<svg
								width="14"
								height="14"
								viewBox="0 0 14 14"
								fill="none"
								class="text-stone-300"
							>
								<path
									d="M3.5 3.5L10.5 10.5M10.5 3.5L3.5 10.5"
									stroke="currentColor"
									stroke-width="1.5"
									stroke-linecap="round"
								/>
							</svg>
						{/if}
					</div>
				{/each}
			</div>

			<!-- Actions -->
			<div class="stagger mt-12 flex items-center gap-3" style="animation-delay: 0.7s">
				<button
					class="cursor-pointer rounded-full px-7 py-3 text-[14px] text-stone-400 transition-colors hover:text-stone-500"
					onclick={restart}
				>
					Try Again
				</button>
				<button
					class="btn px-8 py-3 text-[14px] font-medium text-stone-600"
					onclick={share}
				>
					{shared ? 'Saved!' : 'Share Results'}
				</button>
			</div>
		</div>
	</section>
{/if}
