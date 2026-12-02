<script lang="ts">
	import { Accordion, Anchor, CTAButton, Heading3, Paragraph } from '$lib';
	import BenefitPlusLogo from '$lib/assets/benefit-plus-logo.png';
	import dohodaImage from '$lib/assets/dohoda.pdf';
	import EbenefityLogo from '$lib/assets/ebenefity-logo.png';
	import gdprImage from '$lib/assets/gdpr.pdf';

	const services = [
		{
			name: 'Psychologické poradenství, terapie, psychohygiena',
			length: '50 minut',
			price: '1 000 Kč',
			newPrice: '1 100 Kč'
		},
		{
			name: 'Koučink standard',
			length: '60 minut',
			price: '1 200 Kč',
			newPrice: '1 400 Kč'
		},
		{
			name: 'Zpráva z konzultací na žádost klienta',
			length: 'zhotovení do 7 dní',
			price: '800 Kč',
			newPrice: '900 Kč'
		}
	];
</script>

<div class="grid gap-4 md:hidden">
	{#each services as service}
		<div class="rounded-[24px] bg-xlavender/10 p-5">
			<h2 class="font-bold leading-tight">{service.name}</h2>
			<div class="mt-4 flex items-end justify-between gap-4">
				<p class="text-sm text-xdarkgray">{service.length}</p>
				<div class="text-right">
					<p class="text-lg font-bold">{service.price}</p>
					<p class="text-sm text-xdarkgray">
						nová cena<sup>*</sup> <span class="font-bold text-black">{service.newPrice}</span>
					</p>
				</div>
			</div>
		</div>
	{/each}
</div>

<div
	class="hidden w-full overflow-hidden rounded-[24px] border border-xlavender/30 text-lg md:block"
>
	<table class="min-w-full table-auto text-left">
		<thead class="bg-xlavender/10">
			<tr class="border-b border-xlavender/40">
				<th class="px-5 py-4">Služba</th>
				<th class="px-5 py-4">Délka sezení</th>
				<th class="px-5 py-4 text-right">Aktuální cena</th>
				<th class="px-5 py-4 text-right">Nová cena<sup>*</sup></th>
			</tr>
		</thead>
		<tbody>
			{#each services as service}
				<tr class="border-b border-xlavender/20 last:border-b-0 even:bg-xlavender/5">
					<td class="p-5">{service.name}</td>
					<td class="p-5">{service.length}</td>
					<td class="p-5 text-right font-bold">{service.price}</td>
					<td class="p-5 text-right font-bold">{service.newPrice}</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

<p class="mt-4 text-sm text-xdarkgray">
	<sup>*</sup> Nová cena platí pro nové klienty od 1. 1. 2027, pro stávající klienty od 1. 3. 2027.
</p>

<div
	class="mt-8 flex flex-col items-start gap-3 rounded-[24px] bg-xlavender/10 p-6 sm:flex-row sm:items-center sm:justify-between"
>
	<div>
		<p class="font-bold">Vyberte si termín, který vám vyhovuje</p>
		<p class="mt-1 text-sm text-xdarkgray">Volné termíny uvidíte přímo v rezervačním systému.</p>
	</div>
	<CTAButton title="Objednejte se" />
</div>

<Paragraph>
	Uvedené služby jsou poskytovány za přímou úhradu (nejsem plátce DPH). Vzhledem k tomu, že nejsem
	klinický psycholog, nepracuji v režimu zdravotní péče hrazené pojišťovnami. Tento model spolupráce
	je však pro klienta v mnoha ohledech výhodnější:
</Paragraph>
<ul class="list-inside list-disc ml-4 text-lg">
	<li>
		<span class="font-bold">Absence záznamů v lékařské kartě:</span> Informace o průběhu konzultací jsou
		důvěrné a nejsou přístupné třetím stranám.
	</li>
	<li>
		<span class="font-bold">Jednoduchost:</span> Odpadá nutnost vyřizovat žádanky u specialistů.
	</li>
	<li>
		<span class="font-bold">Flexibilita:</span> Kratší čekací lhůty na termíny než v klinické praxi
	</li>
	<li>
		<span class="font-bold">Efektivita:</span> Finanční spoluúčast klienta je silným motivačním prvkem,
		který prokazatelně urychluje terapeutický proces.
	</li>
</ul>
<Paragraph italic>
	Studentům a lidem v tíživé situaci poskytuji po pečlivém zvážení a předchozí domluvě slevu.
</Paragraph>

<h2 class="text-black font-bold text-3xl mt-8 mb-4 leading-[115%]">
	Podmínky spolupráce a praktické informace
</h2>
<Paragraph
	>Cesta k efektivní terapeutické i koučovací práci vede přes vzájemnou důvěru a respekt k
	dohodnutým pravidlům. Tento jasně nastavený rámec nám umožňuje vytvořit bezpečný a profesionální
	prostor pro naši spolupráci, kterou poskytuji výhradně formou <span class="font-bold"
		>osobního setkání.</span
	></Paragraph
>

<Heading3>Objednání a první kontakt</Heading3>
<Paragraph>
	Nejefektivnějším způsobem pro výběr termínu je <Anchor
		href="https://reenio.cz/cs/redirect/reservationpage/24992"
		external
		cls="underline">on-line rezervační systém</Anchor
	>, kde získáte okamžitý přehled o aktuálně volných termínech.
</Paragraph>

<ul class="list-inside list-disc ml-4 text-lg">
	<li>
		<span class="font-bold">Individuální domluva:</span> Pokud v systému nenajdete vyhovující termín,
		můžete mě kontaktovat e-mailem, SMS zprávou nebo telefonicky.
	</li>
	<li>
		<span class="font-bold">Pokud telefon nezvedám:</span> Pravděpodobně se právě věnuji jinému klientovi.
		Prosím, napište mi SMS nebo e-mail, ozvu se vám zpět, jakmile to bude možné.
	</li>
</ul>

<Heading3>První setkání a terapeutický rámec</Heading3>
<Paragraph>
	Během prvního setkání se vzájemně seznámíme a představím vám svůj způsob práce. Společně se
	podíváme na to, s čím přicházíte, co od spolupráce očekáváte a jaká forma práce by pro vás mohla
	být vhodná. Součástí prvního setkání je také domluva terapeutického rámce a nezbytná
	administrativa.
</Paragraph>

<Heading3>Frekvence a délka spolupráce</Heading3>
<Paragraph>
	V průběhu naší spolupráce se setkáváme zpravidla 1× týdně, ve stálém čase. Pravidelný kontakt,
	zejména v prvních týdnech, vytváří prostor pro vzájemné poznání, navázání terapeutického vztahu a
	postupné porozumění tomu, s čím do terapie přicházíte.
</Paragraph>
<Paragraph>
	Pravidelnost a kontinuita jsou pro hlubinně orientovanou psychoterapii důležité, protože umožňují,
	aby na sebe jednotlivá setkání navazovala a terapeutický proces se mohl postupně prohlubovat.
</Paragraph>
<Paragraph>
	Délka spolupráce není předem stanovena. Také ukončení terapie je součástí terapeutického procesu,
	proto věnujeme závěrečné setkání společnému ohlédnutí a uzavření naší práce.
</Paragraph>

<Heading3>Platební podmínky</Heading3>
<Paragraph>Jako neplátce DPH uvádím ceny konečné.</Paragraph>
<ul class="list-inside list-disc ml-4 text-lg">
	<li>
		<span class="font-bold">Standardní úhrada:</span> Konzultace jsou hrazeny
		<span class="font-bold">předem bankovním převodem</span>. Termín je závazně rezervován po
		připsání platby na účet (nejpozději 2 pracovní dny před setkáním).
	</li>
	<li>
		<span class="font-bold">Dlouhodobá spolupráce:</span> U stálých klientů je po vzájemné dohodě možná
		platba přímo na místě (hotově nebo přes QR kód).
	</li>
	<li>
		<span class="font-bold">Benefity:</span> Přijímám karty Benefit+ a eBenefity. Platbu lze provést
		on-line objednávkou předem, nebo prostřednictvím on-line platebního systému přímo v poradně. U úvodní
		konzultace preferuji úhradu předem.
	</li>
</ul>

<div class="flex flex-col gap-10 justify-start items-start md:flex-row mx-8 mt-6">
	<img
		class="h-8 object-contain max-w-min"
		src={BenefitPlusLogo}
		alt="Benefit+ logo"
		width="2492"
		height="737"
		loading="lazy"
		decoding="async"
	/>
	<img
		class="bg-slate-700 h-8 object-contain max-w-min"
		src={EbenefityLogo}
		alt="eBenefity logo"
		width="219"
		height="48"
		loading="lazy"
		decoding="async"
	/>
</div>

<Heading3>Storno podmínky (Změna a zrušení termínu)</Heading3>
<Paragraph>
	Váš čas i můj čas je cenný. Pokud se na setkání nemůžete dostavit, dejte mi vědět co nejdříve.
</Paragraph>
<ul class="list-inside list-disc ml-4 text-lg">
	<li>
		<span class="font-bold">Více než 24 hodin předem:</span> Zrušení či změna termínu je zdarma (platba
		bude převedena na další termín nebo vrácena).
	</li>
	<li>
		<span class="font-bold">Méně než 24 hodin předem:</span> Účtuji storno poplatek ve výši
		<span class="font-bold">80 %</span> z ceny konzultace.
	</li>
	<li>
		<span class="font-bold">Neomluvená absence:</span> Uhrazená částka propadá v plné výši (<span
			class="font-bold">100 %</span
		>) na pokrytí nákladů na rezervovaný čas.
	</li>
	<li>
		<span class="font-bold">Pozdní příchod:</span> Čas sezení nelze z organizačních důvodů prodloužit,
		cena však zůstává v plné výši.
	</li>
	<li>
		<span class="font-bold">Vzájemná férovost:</span> Pokud zruším termín méně než 24 hodin předem
		nebo se na setkání dostavím se zpožděním, poskytnu vám na příští konzultaci
		<span class="font-bold">slevu ve výši 40 %</span>.
	</li>
</ul>

<Heading3>Etika, důvěrnost a hranice</Heading3>
<ul class="list-inside list-disc ml-4 text-lg">
	<li>
		<span class="font-bold">Kvalita a etika:</span> Pracuji pod pravidelnou odbornou supervizí a řídím
		se etickými kodexy odborných organizací (ČMPS, AIK, ACT+ a ČSAP).
	</li>
	<li>
		<span class="font-bold">Mlčenlivost:</span> Veškeré informace sdílené v rámci konzultací jsou přísně
		důvěrné (s výjimkou zákonné ohlašovací povinnosti).
	</li>
	<li>
		<span class="font-bold">Komunikace:</span> SMS a e-maily využíváme výhradně k organizačním účelům
		(termíny, platby). Obsahová práce probíhá pouze při osobním setkání.
	</li>
	<li>
		<span class="font-bold">Krizová pomoc:</span> Neposkytuji nonstop krizovou intervenci. V případě
		akutní nouze se prosím obraťte na linku důvěry <Anchor
			href="https://www.kriceos.cz/kontakt"
			external>Krizového centra Ostrava</Anchor
		> na tel. <Anchor href="tel:+420596110882" omitBase>596 110 882</Anchor> nebo <Anchor
			href="tel:+420596110883"
			omitBase>596 110 883</Anchor
		>.
	</li>
</ul>

<section class="mt-20" aria-labelledby="faq-heading">
	<h2 id="faq-heading" class="mb-6 text-3xl font-bold leading-[1.15]">Časté dotazy</h2>

	<Accordion title="Berete i děti?" topHr>Ne, pracuji pouze s dospělými.</Accordion>
	<Accordion title="Spolupracujete s pojišťovnami?">
		Nejsem smluvním zařízením zdravotních pojišťoven, neboť nejsem klinický psycholog a neposkytuji
		služby v rámci zdravotní péče. Nemáte záznam ve Vaší zdravotní dokumentaci a informace o Vás
		neposkytuji žádným dalším osobám ani institucím.
	</Accordion>
	<Accordion title="Jak zajišťujete kvalitu poskytovaných služeb?">
		Stále se vzdělávám formou výcviků, kurzů a workshopů. Pracuji pod pravidelnou supervizí
		(individuální i skupinovou). Jsem v sebezkušenostní analýze.
	</Accordion>
	<Accordion title="Dáte mi razítko na propustku z práce?">
		Ano, dám. Ale musíte si ji přinést.
	</Accordion>

	<div class="mt-10 flex justify-center text-center">
		<Heading3>Máte další dotaz? <Anchor href="kontakt">Kontaktujte mne!</Anchor></Heading3>
	</div>
</section>
