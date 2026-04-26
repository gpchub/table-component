<script setup>
import { computed } from 'vue';

const props = defineProps({
    title: {
        type: String,
        default: __('In'),
    },
    url: {
        type: String,
        default: '',
    }
})

const print = (event) => {
    const button = event.target.closest('button');

    // Disable the button to prevent duplicate clicks
    button.disabled = true;

    const iframe = document.createElement('iframe');
    iframe.style.display = 'none';
    iframe.src = props.url;

    function handlePrintReady(event) {
        if (event.data === 'print-ready') {
            window.removeEventListener('message', handlePrintReady);

            if (iframe.contentWindow) {
                iframe.contentWindow.focus();
                iframe.contentWindow.print();
            }

            // Re-enable the button and clean up iframe
            setTimeout(() => {
                document.body.removeChild(iframe);
                button.disabled = false;
            }, 1000);
        }
    }

    window.addEventListener('message', handlePrintReady);
    document.body.appendChild(iframe);
}
</script>

<template>
    <button type="button" @click.prevent="print($event)" v-tooltip :aria-label="__('In')">
        <i class="bi bi-printer text-lg text-sky-700"></i>
    </button>
</template>