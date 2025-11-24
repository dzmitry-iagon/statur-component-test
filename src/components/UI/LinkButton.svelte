<script lang="ts">
	interface ILinkButtonProps {
		name: string;
		href: string;
		icon: string;
	}

	const { name, href, icon }: ILinkButtonProps = $props();
</script>

<a
	class="flex w-full items-center justify-between rounded-xl bg-linear-to-r from-brand-pink-light to-gradient-secondary p-[7px_7px_7px_14px]"
	{href}
>
	<span class="text-4/[22px] font-bold text-text-white">{name}</span>
	<img src={icon} alt={name} />
</a>
