<script>
	import { goto } from '$app/navigation';
</script>
<p class="text-center text-5xl text-red-600 animate-ping">99.9999% of the way there!</p>
<h1 class=" text-5xl text-center text-green-500">Final level! Just choose!</h1>
<button class="text-6xl  inline-block max-w-fit whitespace-normal rounded-[0.5em] bg-linear-to-r from-[#035fff] to-[#03fbff] p-[0.5em] my-1 animate-spin " onclick={goto("/two")}>Are you sure?</button>
<button class="text-6xl  inline-block max-w-fit whitespace-normal rounded-[0.5em] bg-linear-to-r from-[#035fff] to-[#03fbff] p-[0.5em] my-1 animate-spin " onclick={goto("/final")}>Are you sure?</button>
<button class="text-6xl  inline-block max-w-fit whitespace-normal rounded-[0.5em] bg-linear-to-r from-[#035fff] to-[#03fbff] p-[0.5em] my-1 animate-spin " onclick={goto("/one")}>Are you sure?</button>
<button class="text-6xl  inline-block max-w-fit whitespace-normal rounded-[0.5em] bg-linear-to-r from-[#035fff] to-[#03fbff] p-[0.5em] my-1 animate-spin " onclick={goto("/three")}>Are you sure?</button>
