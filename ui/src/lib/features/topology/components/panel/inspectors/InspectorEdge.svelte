<script lang="ts">
	import type { Edge } from '@xyflow/svelte';
	import type { TopologyEdge } from '$lib/features/topology/types/base';
	import InspectorEdgeGroup from './edges/InspectorEdgeGroup.svelte';
	import InspectorEdgeInterface from './edges/InspectorEdgeInterface.svelte';
	import InspectorEdgeHostVirtualization from './edges/InspectorEdgeHostVirtualization.svelte';
	import InspectorEdgeServiceVirtualization from './edges/InspectorEdgeServiceVirtualization.svelte';
	import { edgeWaypoints, clearEdgeWaypoints } from '$lib/features/topology/store';

	let { edge }: { edge: Edge } = $props();

	let edgeData = $derived(edge.data as TopologyEdge);
	let waypointCount = $derived($edgeWaypoints[edge.id]?.waypoints.length || 0);
</script>

<div class="w-full space-y-4">
	{#if edgeData.edge_type === 'HubAndSpoke' || edgeData.edge_type === 'RequestPath'}
		<InspectorEdgeGroup
			groupId={edgeData.group_id}
			sourceBindingId={edgeData.source_binding_id}
			targetBindingId={edgeData.target_binding_id}
		/>
	{:else if edgeData.edge_type === 'Interface'}
		<InspectorEdgeInterface {edge} hostId={edgeData.host_id} />
	{:else if edgeData.edge_type === 'HostVirtualization'}
		<InspectorEdgeHostVirtualization {edge} vmServiceId={edgeData.vm_service_id} />
	{:else if edgeData.edge_type === 'ServiceVirtualization'}
		<InspectorEdgeServiceVirtualization
			{edge}
			containerizingServiceId={edgeData.containerizing_service_id}
		/>
	{:else}
		<div class="space-y-3">
			<p class="text-tertiary text-sm">Unable to display edge details</p>
		</div>
	{/if}

	<!-- Waypoint controls -->
	{#if waypointCount > 0}
		<div
			class="waypoint-controls"
			style="margin-top: 1rem; padding-top: 1rem; border-top: 1px solid #374151;"
		>
			<div style="display: flex; justify-content: space-between; align-items: center;">
				<span style="font-size: 12px; color: #9ca3af;">
					Custom Waypoints: {waypointCount}
				</span>
				<button
					class="btn btn-sm btn-outline-secondary"
					onclick={() => clearEdgeWaypoints(edge.id)}
					type="button"
				>
					Reset Path
				</button>
			</div>
		</div>
	{/if}
</div>
