<script lang="ts">
	interface Props {
		x: number;
		y: number;
		onClick: () => void;
	}

	let { x, y, onClick }: Props = $props();

	let isHovering = $state(false);

	function handleKeyDown(event: KeyboardEvent) {
		if (event.key === 'Enter' || event.key === ' ') {
			event.preventDefault();
			onClick();
		}
	}
</script>

<div
	class="add-waypoint-indicator nopan"
	style="
    position: absolute;
    left: {x}px;
    top: {y}px;
    transform: translate(-50%, -50%);
    cursor: pointer;
    z-index: 999;
  "
	role="button"
	tabindex="0"
	onclick={onClick}
	onkeydown={handleKeyDown}
	onmouseenter={() => (isHovering = true)}
	onmouseleave={() => (isHovering = false)}
>
	<svg width="20" height="20" viewBox="0 0 20 20">
		<circle cx="10" cy="10" r="8" fill={isHovering ? '#3b82f6' : '#60a5fa'} opacity="0.9" />
		<line x1="10" y1="5" x2="10" y2="15" stroke="white" stroke-width="2" />
		<line x1="5" y1="10" x2="15" y2="10" stroke="white" stroke-width="2" />
	</svg>
</div>

<style>
	.add-waypoint-indicator {
		pointer-events: all;
		transition: opacity 0.2s;
	}

	.add-waypoint-indicator:active {
		opacity: 0.7;
	}
</style>
