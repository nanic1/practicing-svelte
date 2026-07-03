<script lang="ts">
    let isLoading = $state(true)

    setTimeout(()=>{
        isLoading=false;
    }, 4000);
</script>

<div class="flex justify-center items-center h-screen">
    <div class="text-center">
        {#if isLoading == true}
            <p>Loading Data</p>
        {/if}

        {#if isLoading == false}
            <h1>Data loaded</h1>
            <p>Your content is loaded.</p>
        {/if}
    </div>
</div>

<style>

</style>