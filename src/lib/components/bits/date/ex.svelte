<script lang="ts">
	import { today, getLocalTimeZone, parseDate, type DateValue } from '@internationalized/date';
	import DatePicker from './date-picker.svelte';

	const tz = getLocalTimeZone();
	let dob = $state<DateValue>();
	let appointment = $state(parseDate('2026-03-15'));
</script>

<!-- Basic with label -->
<DatePicker label="Date of birth" bind:value={dob} />

<!-- Required field -->
<DatePicker label="Appointment" bind:value={appointment} required />

<!-- Future dates only -->
<DatePicker label="Schedule date" bind:value={appointment} minValue={today(tz)} />

<!-- Date range restriction -->
<DatePicker
	label="Booking date"
	bind:value={appointment}
	minValue={today(tz)}
	maxValue={today(tz).add({ months: 3 })}
/>

<!-- Disable weekends -->
<DatePicker
	label="Business day"
	bind:value={appointment}
	isDateDisabled={(d) => [0, 6].includes(d.toDate(tz).getDay())}
/>

<!-- Form submission with name -->
<DatePicker label="Start date" name="start_date" required />

<!-- Disabled state -->
<DatePicker label="Locked date" value={parseDate('2026-01-01')} disabled />

<!-- No label (inline usage) -->
<DatePicker bind:value={dob} onValueChange={(v) => console.log(v)} />
