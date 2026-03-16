<script>
	import { Page, PageAction, PageContent, PageHeader, PageTitle, PageSection } from './index';
</script>

<div class="flex min-h-screen flex-col space-y-6 bg-neutral/20 p-4">
	<Page>
		<PageHeader>
			<PageTitle>Hekk</PageTitle>
			<PageAction>
				<button class="btn btn-primary">add</button>
				<button class="btn btn-primary">edit</button>
			</PageAction>
		</PageHeader>

		<PageContent>
			Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam nihil labore beatae placeat.
			Libero adipisci obcaecati alias at? Quibusdam fuga sunt earum voluptatibus magni dolore facere
			similique provident asperiores nesciunt!
		</PageContent>

		<PageContent blank>
			<div class="grid grid-cols-2 gap-4">
				<PageSection class="h-40">1</PageSection>
				<PageSection class="h-40">2</PageSection>
				<PageSection class="h-40">3</PageSection>
				<PageSection class="h-40">4</PageSection>
			</div>
		</PageContent>
	</Page>
</div>
