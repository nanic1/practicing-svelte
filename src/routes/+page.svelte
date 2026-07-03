<script>
    let price = 100

    let isLoggedIn = $state(false);

    function logout(){
        isLoggedIn = !isLoggedIn;
    }
</script>

<div class="flex justify-center items-center h-screen">
    <div class="text-center">
        <p>Discounted price: {price * 0.9}</p>
        
        <button
        class="px-4 py-2 bg-green-700 text-white rounded"
        onclick={logout}
        >Toggle</button>

        <p>{isLoggedIn ? "Welcome back!": "Please login."}</p>
    </div>
</div>

<style>

</style>