<script lang="ts">
	import './layout.css';
	import { AppBar, AppLayout, NavItem, settings } from 'svelte-ux';
	import { page } from '$app/state';
	import { asset, resolve } from '$app/paths';
	import { mdScreen } from '@layerstack/svelte-stores';
	import IconMdiAlphaACircleOutline from '~icons/mdi/alpha-a-circle-outline';
	import IconMdiAlphaBCircleOutline from '~icons/mdi/alpha-b-circle-outline';
	import IconMdiAlphaCCircleOutline from '~icons/mdi/alpha-c-circle-outline';

	let { data, children } = $props();

	const appName = $derived(data.brand?.name ?? 'App');
	const favicon = $derived(
		data.brand ? `${data.brand.hubUrl}/branding/favicon.ico` : asset('/favicon.png')
	);

	const { showDrawer } = settings();

	$effect(() => {
		$showDrawer = $mdScreen;
	});
</script>

<svelte:head>
	<title>{page.data.title ? `${page.data.title} · ${appName}` : appName}</title>
	<link rel="icon" href={favicon} />
	{#if data.brand}
		<!-- eslint-disable-next-line svelte/no-at-html-tags -- built from values validated by parseBrand -->
		{@html data.brand.styleTag}
	{/if}
</svelte:head>

{#if data.isAuthenticated}
	<AppLayout>
		<svelte:fragment slot="nav">
			<NavItem
				currentUrl={page.url}
				path="/"
				text="A -- ALPHA"
				class="mt-2 justify-start pl-[2em] font-bold transition-shadow duration-200 hover:shadow-[0_0_10px_var(--color-primary)]"
				icon={IconMdiAlphaACircleOutline}
			/>
			<NavItem
				currentUrl={page.url}
				path="/"
				text="B -- BETA"
				class="mt-2 justify-start pl-[2em] font-bold transition-shadow duration-200 hover:shadow-[0_0_10px_var(--color-primary)]"
				icon={IconMdiAlphaBCircleOutline}
			/>
			<NavItem
				currentUrl={page.url}
				path="/"
				text="C -- CHARLIE"
				class="mt-2 justify-start pl-[2em] font-bold transition-shadow duration-200 hover:shadow-[0_0_10px_var(--color-primary)]"
				icon={IconMdiAlphaCCircleOutline}
			/>
		</svelte:fragment>

		<AppBar head={false} class="bg-primary text-primary-content">
			<div slot="title" class="ml-2 text-lg font-medium">
				<a href={resolve('/')} class="flex items-center gap-2">
					{#if data.brand}
						<img
							src="{data.brand.hubUrl}/branding/logo.png"
							alt={data.brand.name}
							class="h-8 w-auto"
						/>
					{/if}
					Loom-App
				</a>
			</div>
			<div slot="actions">
				<a href="/auth/logout">Sign out</a>
			</div>
		</AppBar>

		<main>
			{@render children()}
		</main>
	</AppLayout>
{:else}
	<main>
		{@render children()}
	</main>
{/if}
