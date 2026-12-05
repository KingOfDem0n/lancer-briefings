<template>
	<div class="event">
		<div class="name">
			<h1>{{ event.title }}</h1>
		</div>
		<img class="center-img" :src="event.thumbnail" />
		<div class="preview">
			{{ getPreview }}
		</div>
		<a @click.prevent="selectEvent">Read More</a>
	</div>
</template>

<style scoped>
.center-img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 30%; /* Optional: ensure width is less than 100% */
}
</style>

<script>
import EventModal from "@/components/modals/EventModal.vue";

import removeMd from "remove-markdown";

export default {
	name: "Event",
	components: {
		EventModal,
	},
	props: {
		event: {
			type: Object,
			required: true,
		},
	},
	data() {
		return {
			removeMd,
		};
	},
	computed: {
		getPreview() {
			return this.removeMd(this.event.content).substring(0, 200) + "...";
		},
	},
	methods: {
		selectEvent() {
			this.$emit('select-event', this.event)
		}
	}
}
</script>
