<script lang="ts">
	interface Props {
		x: number;
		y: number;
		isDragging: boolean;
		onDragStart: (event: MouseEvent) => void;
		onDelete: () => void;
	}

	let { x, y, isDragging, onDragStart, onDelete }: Props = $props();

	let isHovering = $state(false);
</script>

<div
	class="waypoint-handle"
	style="
    position: absolute;
    left: {x}px;
    top: {y}px;
    transform: translate(-50%, -50%);
    cursor: {isDragging ? 'grabbing' : 'grab'};
    z-index: 1000;
    transition: {isDragging ? 'none' : 'left 0.1s ease-out, top 0.1s ease-out'};
  "
	role="button"
	tabindex="0"
	onmousedown={onDragStart}
	onmouseenter={() => (isHovering = true)}
	onmouseleave={() => (isHovering = false)}
>
	<!-- Waypoint circle -->
	<svg width="16" height="16" viewBox="0 0 16 16">
		<circle cx="8" cy="8" r="6" fill="white" stroke="#3b82f6" stroke-width="2" />
	</svg>

	<!-- Delete button on hover -->
	{#if isHovering && !isDragging}
		<button
			class="delete-button"
			style="
        position: absolute;
        top: -8px;
        right: -8px;
        width: 16px;
        height: 16px;
        border-radius: 50%;
        background: #ef4444;
        border: 1px solid white;
        color: white;
        font-size: 10px;
        line-height: 14px;
        cursor: pointer;
        padding: 0;
      "
			onclick={onDelete}
			type="button"
		>
			×
		</button>
	{/if}
</div>

<style>
	.waypoint-handle {
		pointer-events: all;
	}

	.delete-button:hover {
		background: #dc2626;
	}
</style>
