<script>
    let isDisabled = $state(true);

    function clickButton() {
        console.log("Button clicked!");
    }
</script>

<div class="flex justify-center items-center h-screen">
    <div class="text-center">
        <button
        disabled={isDisabled}
        class="px-4 py-2 bg-blue-500 text-white rounded disabled:bg-gray-400"
        onclick={clickButton}
        >
            Click me
        </button>

        <button
        class="px-4 py-2 bg-green-700 text-white rounded"
        onclick={() => isDisabled = !isDisabled}
        >
            Toggle
        </button>

    </div>
    
</div>