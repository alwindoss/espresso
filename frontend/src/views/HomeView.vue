<template>
    <div class="container">
        <img src="/espresso.png" class="logo" alt="Wails logo" />
        <div class="options-list">
            <div class="option">
                <p>Disable automatic suspending</p>
                <ToggleSwitch v-model="disableAutoSuspendChecked" />
            </div>
            <div class="option">
                <p>Disable screen blanking and locking</p>
                <ToggleSwitch v-model="disableAutoBlankingAndLocking" />
            </div>
        </div>
    </div>
</template>
<style lang="css" scoped>
.container {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.logo {
    width: 250px;
    border-radius: 50%;
    /* Makes the edges round */
    object-fit: cover;
    /* Prevents the image from stretching or distorting */
}

/* NEW: Container to control the layout size of your settings block */
.options-list {
    display: flex;
    flex-direction: column;
    gap: 15px;
    width: 100%;
    max-width: 400px; /* Adjust this width value to match your desired UI spacing */
}

.option {
    display: flex;
    align-items: center;
    justify-content: space-between; /* FIX: Pushes text to the left wall and toggle to the right wall */
    width: 100%;
    gap: 30px;
}

.option p {
    margin: 0;
    text-align: left; /* FIX: Guarantees text begins at the same left margin line */
}
</style>

<script setup>
import { ToggleSwitch } from 'primevue';

import { ref } from 'vue';

const disableAutoSuspendChecked = ref(false);
const disableAutoBlankingAndLocking = ref(false);


</script>