<script lang="ts">
	import { DEFAULT_SWAPPER_ID, SWAPPERS, type SwapperId } from '#lib/constants/swap-gcode.js';

	let {
		value = $bindable(DEFAULT_SWAPPER_ID),
		disabled = false
	}: {
		value?: SwapperId;
		disabled?: boolean;
	} = $props();
</script>

<div
	class="inline-flex rounded-full border border-line bg-surface-2 p-1"
	role="group"
	aria-label="Plate swapper"
	data-testid="swapper-select"
>
	{#each SWAPPERS as item (item.id)}
		<button
			type="button"
			class="inline-flex h-9 items-center rounded-full px-4 text-sm font-semibold transition-colors duration-150 hover:text-ink disabled:pointer-events-none disabled:opacity-35"
			class:bg-primary={value === item.id}
			class:text-on-primary={value === item.id}
			class:text-ink-2={value !== item.id}
			{disabled}
			aria-pressed={value === item.id}
			onclick={() => (value = item.id)}
		>
			{item.label}
		</button>
	{/each}
</div>
