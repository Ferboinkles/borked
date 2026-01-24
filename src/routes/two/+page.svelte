<script>
	import { goto } from '$app/navigation';
	let heehee = $state(1);
	$effect(()=>{if (heehee === 149){goto("/three")}});
</script>
<p class="text-center text-5xl text-red-600 animate-ping">99.99% of the way there!</p>
<p class="text-center text-5xl text-red-600 ">Find the correct button from 1-250!</p>
<div class="text-center">
	<input
		id="heehee"
		class="mx-auto w-20 invalid:outline-red-500 disabled:cursor-not-allowed rounded-3xl animate-spin"
		bind:value={heehee}
		type="number"
		min="1"
	/></div>
{#if heehee !== null && heehee > 1 && heehee !== ""}
	<p class="mx-auto max-w-fit text-2xl text- text-shadow-2xs md:text-3xl text-green-400 animate-spin">
		Never gonna give you up!
	</p>
{/if}
{#if heehee<=0}
	<p class="mx-auto max-w-fit text-2xl text-green-400 text-shadow-2xs md:text-3xl animate-spin">
		Go away!
	</p>
{/if}
{#if heehee === 67 || heehee === 69 ||  heehee === 167  ||  heehee >= 250 ||  heehee <= 1}
	<iframe
		width="1120"
		height="720"
		src="https://www.youtube.com/embed/Ay8lynMZ4mE?autoplay=1&si=Qc9XWu8z3nK0vgc7"
		title="Imagine getting rickrolled"
		allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
		referrerpolicy="strict-origin-when-cross-origin"
		allowfullscreen
	></iframe>
{/if}


