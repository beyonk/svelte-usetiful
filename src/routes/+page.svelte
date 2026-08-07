<script>
  import ProductTour from '$lib/Usetiful.svelte'
</script>

<ProductTour token={import.meta.env.VITE_USETIFUL_TOKEN} tags={{ role: 'user' }} />
