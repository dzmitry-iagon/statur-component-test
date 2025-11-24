<script lang="ts">
	import LauncherBlock from '../components/LauncherBlock.svelte';
	import { LAUNCHER_CONST } from '../const';
	const { LAUNCHER_STEPS_DATA } = LAUNCHER_CONST;
</script>

<LauncherBlock {...LAUNCHER_STEPS_DATA[0]} />
