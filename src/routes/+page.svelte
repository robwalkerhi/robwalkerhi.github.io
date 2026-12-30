<script lang="ts">
	import Tree from './Tree.svelte';
	import Years from './Years.svelte';
	import { clickoutside } from '@svelte-put/clickoutside';

	let defaultSelectedRingId = 1000;
	let selectedRingId = $state(defaultSelectedRingId);

	function onClick(e) {
		selectedRingId = parseInt(e.target.id);
	}

	function onClickOutside() {
		selectedRingId = defaultSelectedRingId;
	}

</script>

<svelte:head>
	<title>Rob Walker</title>
	<meta name="description" content="A tree with a ring for every year. Click one to see what happened." />
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://robwalkerhi.com/" />
	<meta property="og:title" content="Rob Walker" />
	<meta property="og:description" content="A tree with a ring for every year. Click one to see what happened." />
	<meta property="og:image" content="https://robwalkerhi.com/og.png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:image:alt" content="Blue line drawing of tree rings" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="sm:w-3/4 m-auto mt-8" use:clickoutside onclickoutside={onClickOutside}>
	<Tree
		selectedRingId={selectedRingId}
		onClick={onClick}
	/>
</div>
<Years selectedRingId={selectedRingId} />

