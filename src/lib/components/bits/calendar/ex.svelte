<script lang="ts">
	import { today, getLocalTimeZone, parseDate } from '@internationalized/date';
	import Calendar from './calendar.svelte';

	const tz = getLocalTimeZone();
	let selectedDate = $state(today(tz));
	let bookedDate = $state(parseDate('2026-03-15'));
</script>

<!-- Basic single date picker -->
<Calendar bind:value={selectedDate} />

<!-- Controlled with callback -->
<Calendar bind:value={selectedDate} onValueChange={(v) => console.log('Selected:', v)} />

<!-- Restrict to future dates only -->
<Calendar bind:value={selectedDate} minValue={today(tz)} />

<!-- Disable weekends -->
<Calendar
	bind:value={selectedDate}
	isDateDisabled={(date) => date.toDate(tz).getDay() === 0 || date.toDate(tz).getDay() === 6}
/>

<!-- No fixed weeks (variable height) -->
<Calendar bind:value={selectedDate} fixedWeeks={false} />

<!-- Read-only display -->
<Calendar value={bookedDate} disabled />

<!-- Custom width -->
<Calendar bind:value={selectedDate} class="w-full" />
