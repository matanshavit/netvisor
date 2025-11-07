<script lang="ts">
	import {
		type EdgeProps,
		getSmoothStepPath,
		BaseEdge,
		EdgeLabel,
		getBezierPath,
		getStraightPath,
		useSvelteFlow
	} from '@xyflow/svelte';
	import {
		topology,
		topologyOptions,
		edgeWaypoints,
		selectedEdge,
		addWaypoint,
		updateWaypoint,
		removeWaypoint
	} from '../store';
	import type { TopologyEdge, Waypoint } from '../types/base';
	import { edgeTypes } from '$lib/shared/stores/metadata';
	import WaypointHandle from './WaypointHandle.svelte';
	import AddWaypointIndicator from './AddWaypointIndicator.svelte';

	// Get viewport methods for coordinate transformation
	const { screenToFlowPosition, flowToScreenPosition } = useSvelteFlow();

	let {
		id,
		sourceX,
		sourceY,
		sourcePosition,
		targetX,
		targetY,
		targetPosition,
		markerEnd,
		markerStart,
		sourceHandleId,
		targetHandleId,
		style,
		label,
		data
	}: EdgeProps = $props();

	const nodes = $derived($topology.nodes);

	const edgeData = data as TopologyEdge;
	const edgeTypeMetadata = edgeTypes.getMetadata(edgeData.edge_type);

	let hideEdge = $derived($topologyOptions.hide_edge_types.includes(edgeData.edge_type));

	// Calculate path through waypoints using smooth curves
	function calculatePathWithWaypoints(
		waypoints: Waypoint[],
		sourceX: number,
		sourceY: number,
		targetX: number,
		targetY: number,
		isMultiHop: boolean,
		offset: number
	): string {
		if (waypoints.length === 0) {
			// No waypoints, return empty string to use default path
			return '';
		}

		// For multi-hop edges, adjust first and last segments to respect offset
		// This maintains compatibility with existing multi-hop routing

		// Build path through: source → waypoint1 → ... → waypointN → target
		const points = [
			{ x: sourceX, y: sourceY },
			...waypoints.map((wp) => ({ x: wp.x, y: wp.y })),
			{ x: targetX, y: targetY }
		];

		// Create smooth path through points using quadratic bezier curves
		let pathData = `M ${points[0].x} ${points[0].y}`;

		for (let i = 1; i < points.length; i++) {
			const current = points[i];

			if (i === points.length - 1) {
				// Last segment: just line to target
				pathData += ` L ${current.x} ${current.y}`;
			} else {
				// Create smooth curve through waypoint
				const next = points[i + 1];

				// Calculate control point for smooth curve
				const controlX = current.x;
				const controlY = current.y;

				// Quadratic curve to midpoint between current and next
				const midX = (current.x + next.x) / 2;
				const midY = (current.y + next.y) / 2;

				pathData += ` Q ${controlX} ${controlY}, ${midX} ${midY}`;
			}
		}

		return pathData;
	}

	// Calculate dynamic offset for multi-hop edges
	function calculateDynamicOffset(isMultiHop: boolean): number {
		if (!isMultiHop) {
			return 20; // Default offset for single-hop
		}

		// Determine routing direction from edge handles
		const routingLeft = sourceHandleId == 'Left' || targetHandleId == 'Left';

		// Find the bounding box of the edge path
		const minX = Math.min(sourceX, targetX);
		const maxX = Math.max(sourceX, targetX);
		const minY = Math.min(sourceY, targetY);
		const maxY = Math.max(sourceY, targetY);

		let maxOutcrop = 0;

		// Check all nodes to find intermediate subnets
		for (const node of nodes) {
			// Skip if node is outside the vertical range of the edge
			if (node.position.y <= minY || node.position.y >= maxY) {
				continue;
			}

			// Check if this node is a subnet in the path
			if (node.node_type == 'SubnetNode') {
				const nodeLeft = node.position.x;
				const nodeRight = node.position.x + (node.size.x || 0);

				if (routingLeft) {
					// Check how far left this node extends beyond our leftmost point
					const outcrop = minX - nodeLeft;
					maxOutcrop = Math.max(maxOutcrop, outcrop);
				} else {
					// Check how far right this node extends beyond our rightmost point
					const outcrop = nodeRight - maxX;
					maxOutcrop = Math.max(maxOutcrop, outcrop);
				}
			}
		}

		// Return calculated offset with padding, or minimum offset
		const padding = 50;
		const minimumOffset = 100;
		return Math.max(minimumOffset, maxOutcrop + padding);
	}

	let [edgePath, labelX, labelY] = $derived.by(() => {
		// Check if this edge has custom waypoints (access store reactively)
		const waypoints = $edgeWaypoints[id]?.waypoints || [];
		const isMultiHop = (edgeData.is_multi_hop as boolean) || false;
		const offset = calculateDynamicOffset(isMultiHop);

		if (waypoints.length > 0) {
			// Calculate custom path through waypoints
			const customPath = calculatePathWithWaypoints(
				waypoints,
				sourceX,
				sourceY,
				targetX,
				targetY,
				isMultiHop,
				offset
			);

			// Calculate label position at midpoint of path
			// Use middle waypoint if odd number, or between middle two if even
			let labelPoint;
			if (waypoints.length % 2 === 1) {
				// Odd number: use middle waypoint
				labelPoint = waypoints[Math.floor(waypoints.length / 2)];
			} else {
				// Even number: midpoint between two middle waypoints
				const mid1 = waypoints[waypoints.length / 2 - 1];
				const mid2 = waypoints[waypoints.length / 2];
				labelPoint = {
					x: (mid1.x + mid2.x) / 2,
					y: (mid1.y + mid2.y) / 2
				};
			}

			return [customPath, labelPoint.x, labelPoint.y];
		}

		// No waypoints: use existing automatic routing logic

		const basePathProperties = {
			sourceX,
			sourceY,
			sourcePosition,
			targetX,
			targetY,
			targetPosition
		};

		switch (edgeTypeMetadata.edge_style) {
			case 'straight':
				return getStraightPath(basePathProperties);
			case 'smoothstep':
				return getSmoothStepPath({
					...basePathProperties,
					borderRadius: 10,
					offset
				});
			case 'bezier':
				return getBezierPath(basePathProperties);
			case 'simplebezier':
				return getBezierPath(basePathProperties);
			case 'step':
				return getSmoothStepPath({
					...basePathProperties,
					borderRadius: 10,
					offset
				});
		}
	});

	let labelOffsetX = $state(0);
	let labelOffsetY = $state(0);
	let isDragging = $state(false);
	let dragStartX = 0;
	let dragStartY = 0;

	function onDragStart(event: DragEvent) {
		isDragging = true;
		dragStartX = event.clientX - labelOffsetX;
		dragStartY = event.clientY - labelOffsetY;
	}

	function onDrag(event: DragEvent) {
		if (event.clientX === 0 && event.clientY === 0) return; // Ignore end drag event
		labelOffsetX = event.clientX - dragStartX;
		labelOffsetY = event.clientY - dragStartY;
	}

	function onDragEnd() {
		isDragging = false;
	}

	// Waypoint interaction state
	let isHoveringEdge = $state(false);
	let draggingWaypointId = $state<string | null>(null);

	// Get current waypoints for this edge
	let currentWaypoints = $derived($edgeWaypoints[id]?.waypoints || []);

	// Calculate add-waypoint indicator positions (every ~100px along path)
	let addWaypointPositions = $derived.by(() => {
		// Only show if this edge is selected and hovering
		if ($selectedEdge?.id !== id || !isHoveringEdge) return [];

		// For MVP, place indicators at regular intervals along straight line from source to target
		const positions: { x: number; y: number; index: number }[] = [];
		const numIndicators = 3; // Show 3 add-waypoint indicators

		for (let i = 1; i <= numIndicators; i++) {
			const t = i / (numIndicators + 1); // Fraction along path
			positions.push({
				x: sourceX + (targetX - sourceX) * t,
				y: sourceY + (targetY - sourceY) * t,
				index: i - 1
			});
		}

		return positions;
	});

	// Waypoint drag handlers
	function handleWaypointDragStart(waypointId: string, event: MouseEvent) {
		event.preventDefault();
		draggingWaypointId = waypointId;

		// Add global mouse event listeners
		document.addEventListener('mousemove', handleWaypointDrag);
		document.addEventListener('mouseup', handleWaypointDragEnd);
	}

	function handleWaypointDrag(event: MouseEvent) {
		if (!draggingWaypointId) return;

		// Convert screen coordinates to flow coordinates
		const flowPos = screenToFlowPosition({ x: event.clientX, y: event.clientY });

		// Update waypoint position in flow space
		updateWaypoint(id, draggingWaypointId, flowPos.x, flowPos.y);
	}

	function handleWaypointDragEnd() {
		draggingWaypointId = null;
		document.removeEventListener('mousemove', handleWaypointDrag);
		document.removeEventListener('mouseup', handleWaypointDragEnd);
	}

	function handleAddWaypoint(position: { x: number; y: number; index: number }) {
		const waypointId = `wp-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;

		// Get source and target node IDs from edge data
		const sourceNodeId = edgeData.source as string;
		const targetNodeId = edgeData.target as string;

		addWaypoint(id, { id: waypointId, x: position.x, y: position.y }, sourceNodeId, targetNodeId);
	}

	function handleDeleteWaypoint(waypointId: string) {
		removeWaypoint(id, waypointId);
	}
</script>

{#if !hideEdge}
	<!-- Edge path with hover detection -->
	<g
		role="presentation"
		onmouseenter={() => (isHoveringEdge = true)}
		onmouseleave={() => (isHoveringEdge = false)}
	>
		<BaseEdge path={edgePath} {markerEnd} {markerStart} {style} {id} />
	</g>

	<!-- Show waypoint handles if edge is selected -->
	{#if $selectedEdge?.id === id}
		{#each currentWaypoints as waypoint (waypoint.id)}
			<WaypointHandle
				x={waypoint.x}
				y={waypoint.y}
				isDragging={draggingWaypointId === waypoint.id}
				onDragStart={(event) => handleWaypointDragStart(waypoint.id, event)}
				onDelete={() => handleDeleteWaypoint(waypoint.id)}
			/>
		{/each}

		<!-- Show add-waypoint indicators on hover -->
		{#each addWaypointPositions as position (position.index)}
			<AddWaypointIndicator
				x={position.x}
				y={position.y}
				onClick={() => handleAddWaypoint(position)}
			/>
		{/each}
	{/if}

	{#if label}
		<EdgeLabel x={labelX + labelOffsetX} y={labelY + labelOffsetY} style="background: none;">
			<div
				class="card text-secondary nopan"
				style="font-size: 12px; font-weight: 500; padding: 0.5rem 0.75rem; border-color: rgb(55 65 81); cursor: {isDragging
					? 'grabbing'
					: 'grab'};"
				draggable="true"
				role="button"
				tabindex="0"
				ondragstart={onDragStart}
				ondrag={onDrag}
				ondragend={onDragEnd}
			>
				{label}
			</div>
		</EdgeLabel>
	{/if}
{/if}
