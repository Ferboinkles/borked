<script>
	import { goto } from '$app/navigation';
	let mrrp = $state(0)
	let meep = $state(0)
	let moop = $state(0)
</script>
<p class="text-center text-5xl text-red-600 animate-ping">99.999% of the way there!</p>
<h1 class=" text-5xl text-center text-green-500">Get two numbers to add up to 548!</h1>
<button class="m-20text-center text-4xl text-red-500 " onclick={() =>{ mrrp = Math.floor(Math.random() * 300)}}>
	Generate: {mrrp}
</button>
<button class="m-20 text-center text-4xl text-red-500 " onclick={() =>{ meep = Math.floor(Math.random() * 300)}}>
	Generate: {meep}
</button>
<button class="m-20 text-center text-4xl text-red-500 " onclick={() =>{ moop = Math.floor(Math.random() * 300)}}>
	Generate: {moop}
</button>
<button class="text-8xl text-fuchsia-600 text-center">Total:{mrrp+meep+moop}</button>
{#if mrrp+meep+moop===548}
<button class="m-20 text-8xl text-fuchsia-600 text-center" onclick={goto("/quatre")}>Go back to Level 1</button>
{/if}
