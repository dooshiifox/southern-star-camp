<script module lang="ts">
	import type { Snippet } from "svelte";

	// The captions and alt text has taken me probably 6 hours across 2 days.
	// Good luck next year!
	// Remember - We're furries. We care about everyone, including the
	// visually-impaired. Don't skimp out on alt text.
	export const FILES: ReadonlyArray<{
		file: `${string}.${"jpg" | "jpeg" | "png" | "webp"}`;
		alt: string;
		caption: string | Snippet;
	}> = [
		{
			file: "asset-logo.png",
			alt: 'Digital art. A starry background with a constellation of a paw in the center. Around it are the words "Southern Star Summer Camp"',
			caption: logo,
		},
		{
			file: "asset-poster.jpg",
			alt: "Digital art. Four furries sit around a campfire. One, a warthog, points to the starry sky, where a constellation of a paw and the southern cross can be seen.",
			caption: poster,
		},
		{
			file: "asset-sticker-color.png",
			alt: 'Digital art. A circular design. Around the outside are the the words "Southern Star Summer Camp". In the middle is a tree with a paw on it and "2026"',
			caption: sticker,
		},
		{
			file: "asset-badge-camper.png",
			alt: 'A black and white badge. Swirling artwork covers the top two-thirds, while the bottom reads "Camper. Southern Star Summer Camp 2026"',
			caption:
				"The badge for all campers at the event. Everyone attending camp got one, but we weren't made to wear it.",
		},
		{
			file: "asset-badge-staff.png",
			alt: 'A black and red badge. Swirling artwork covers the top two-thirds, while the bottom reads "Staff. Southern Star Summer Camp 2026"',
			caption:
				"The badge worn by all staff at the event. It was always easy to find someone who knew their stuff!",
		},
		{
			file: "asset-logo-large.png",
			alt: "Digital art. A starry background with a constellation of a paw in the center.",
			caption: logo_tall,
		},
		{
			file: "fri-0010.jpg",
			alt: "Two people lean against each other inside a builing. One is doing a peace sign.",
			caption: "The first picture taken on camp!",
		},
		{
			file: "polaroid-m6.jpg",
			alt: "Scan of polaroid. Someone holds a peace sign in front of a whiteboard.",
			caption:
				"The polaroid whiteboard! And, of course, the first photo on it!",
		},
		{
			file: "telegram_allotrope_2026-11-20_14-59.jpg",
			alt: "A melon with a crudely-drawn eye on it sitting on a windowsill.",
			caption: "This stayed in the bunk room watching for the whole camp.",
		},
		{
			file: "lilac_1526.jpg",
			alt: "Three people sit at a table, with a couple more in the background. One person is eating chips, another is on their phone.",
			caption: "Gotta pass time waiting for everyone else to show.",
		},
		{
			file: "fri-0011.jpg",
			alt: "A half-eaten slice of cake sits on a short metal pole outside.",
			caption: "Are you sure you still wanna eat that?",
		},
		{
			file: "lilac_1534.jpg",
			alt: "Three people sit around a table in a kitchen, smiling at the camera. On the table is an open bag of chips and some paper and scissors.",
			caption: "Kitchen crew got aquainted with their prison quickly.",
		},
		{
			file: "fri-0012.jpg",
			alt: 'A shed. On the left is a hanging sign saying "Dry" with some wood inside. On the right a sign says "Wet" and is completely filled.',
			caption: "Gotta feed the fire somehow.",
		},
		{
			file: "fri-0017.jpg",
			alt: "A large flat backyard with tall trees in the back. The picture was taken at grass-level.",
			caption: "The backyard was massive and lovely!",
		},
		{
			file: "fri-0027.jpg",
			alt: "A wide campsite building taken from behind.",
			caption: "The building was also massive.",
		},
		{
			file: "fri-0028.jpg",
			alt: "A grass clearing leading into a bush walk.",
			caption: "The hard-to-find entrance into a bush walk.",
		},
		{
			file: "fri-0030.jpg",
			alt: "A stream runs down the middle, surrounded by mildly-dense bush. A fallen tree stretches the stream.",
			caption: "Peaceful.",
		},
		{
			file: "fri-0034.jpg",
			alt: "A clearing in the middle of dense trees. The grass stretches to eye-height.",
			caption:
				"A nice place to sit and relax. If the grass doesn't get in your face.",
		},
		{
			file: "fri-0052.jpg",
			alt: "Stairs curving and leading up, covered by trees. The ground is covered in leaves.",
			caption: "No... not the stairs...",
		},
		{
			file: "fri-0055.jpg",
			alt: "Several people crowd around a small television playing an unknown game.",
			caption: "Someone bought their PS2!",
		},
		{
			file: "fri-0058.jpg",
			alt: "Three people standing inside smiling at the camera, the middle with their arms around each person. One is wearing a black fox mask.",
			caption: "Friends got made quickly.",
		},
		{
			file: "polaroid-g4.jpg",
			alt: "Scan of polaroid. Five people sit around a small coffee table playing Uno. Another person is standing.",
			caption:
				"One can only imagine how loud it would be when someone forgets to say Uno.",
		},
		{
			file: "fri-0059.jpg",
			alt: "Two people looknig at the camera with a fursuit head, paws, and a tail on. One is a canid while the other is a cat.",
			caption: "I'm shocked it took until dusk for anyone to start suiting.",
		},
		{
			file: "fri-0061.jpg",
			alt: "A selfie. The person holding the camera points behind them where two people are drawing while two others watch.",
			caption: "Some of our local artists taking the break time to draw.",
		},
		{
			file: "fri-0062.jpg",
			alt: "A handmade remote-controlled plane and a guitar with a rainbow strap laying on the floor",
			caption: "Everyone was excited to show off their hobbies.",
		},
		{
			file: "lilac_1551.jpg",
			alt: "A person standing outside is catching a handmade remote-controlled plane and holding a remote controller for it. They're smiling.",
			caption: "Thing is, everyone's hobbies are so awesome.",
		},
		{
			file: "fri-0063.jpg",
			alt: "Someone standing whilst holding an iPad and a cup. The screen shows a stylised drawing of a warthog.",
			caption: "Camps are exhausting. Gotta stay awake somehow!",
		},
		{
			file: "polaroid-4.jpg",
			alt: "Scan of polaroid. One person does a double thumbs-up while someone in the background looks and smiles.",
			caption: "The caffiene hit.",
		},
		{
			file: "fri-0142.jpg",
			alt: "A person sits on a couch playnig a guitar.",
			caption:
				"There were multiple people there able to play the guitar and all of them were so talented!",
		},
		{
			file: "fri-0145.jpg",
			alt: "Two people sitting on a couch. Both are smiling at the camera, though the left is sticking their tongue out and doing a peace sign.",
			caption: "Two bros chillin on a sofa one foot apart cause they are gay.",
		},
		{
			file: "lilac_1557.jpg",
			alt: "Six people sit around a table playing an unknown board game. One is looking at the camera, the rest seem focused.",
			caption: "Seems intense.",
		},
		{
			file: "polaroid-bingus.jpg",
			alt: "Scan of a sticker. The bottom two-thirds are a correctly-printed warthog fursona, while the top third is a crudely-drawn face for it in permanent marker.",
			caption: "The sticker printer failed halfway through. Tragic.",
		},
		{
			file: "polaroid-m4.jpg",
			alt: "Scan of polaroid. A person holds up a large hand-crafted remote-controlled aeroplane. They look proud of themselves.",
			caption: "Proud.",
		},
		{
			file: "polaroid-m8.jpg",
			alt: "Scan of polaroid. Two people sit on a couch casually, with one person's long tail wrapped around both of them.",
			caption:
				"Two more bros chillin on a sofa. Damn you'd think this is a furry event with how many gay men there are.",
		},
		{
			file: "fri-0146.jpg",
			alt: "A nighttime shot of part of the camp building. It's hard to see much.",
			caption: "Goodnight camp!",
		},
		{
			file: "sat-0148.jpg",
			alt: "A person cleaning in a kitchen.",
			caption: "Thank you to our wonderful chefs!",
		},
		{
			file: "sat-0153.jpg",
			alt: "A person standing with their tongue out. In one hand they hold a box of Rice Pops, and in the other they make a peace sign.",
			caption: "Breakfast time!!!",
		},
		{
			file: "polaroid-g9.jpg",
			alt: "Scan of polaroid. Four hash browns stacked on a plate.",
			caption:
				"There weren't enough. There were never going to be enough. Furries crave the potato.",
		},
		{
			file: "lilac_1564.jpg",
			alt: "Tall silos with paintings on the side are framed by trees.",
			caption: silo_art,
		},
		{
			file: "sat-0161.jpg",
			alt: "A trio of people look over a table of items at a farmer's market.",
			caption: "Anything look good at the Saturday farmer's market?",
		},
		{
			file: "lilac_1566.jpg",
			alt: "A person in a bird fursuit head is looking through boxes of things as close as they can physically get, with their eyes shielding the light.",
			caption: "Bird searching for worms?",
		},
		{
			file: "sat-0169.jpg",
			alt: "A group of people stand over a table with at least a hundred DVDs on it.",
			caption: "The endless movie night.",
		},
		{
			file: "sat-0172.jpg",
			alt: "A red wooden shack with Māori carvings engraved into it.",
			caption: whare,
		},
		{
			file: "polaroid-levi boom.jpg",
			alt: "Scan of a sticker. The bottom four-fifths are a correctly-printed canid fursona, while the top fifth is what appears to be a chef hat in permanent marker.",
			caption:
				"Bro got a fursona and refsheet designed for him AT CAMP. Awesome.",
		},
		{
			file: "sat-0177.jpg",
			alt: "A person in a kitchen looking over a tremendous amount of chips, bread, and other food.",
			caption: "Lunch crew looks a bit hungry...",
		},
		{
			file: "sat-0186.jpg",
			alt: "A lit fireplace surrounded by safety grates.",
			caption: "Keeping warm in the Spring.",
		},
		{
			file: "sat-0187.jpg",
			alt: "A table with various stickers, pins, posters, and other crafts for sale.",
			caption: "One of the tables at the dealers den.",
		},
		{
			file: "sat-0222.jpg",
			alt: 'Two tables. One has the words "Scheme & Scamper" on it and a lot of stickers and pins and prints for sale. The other has some prints for sale and two people working on artwork.',
			caption: dealers_den,
		},
		{
			file: "polaroid-s7.jpg",
			alt: "Scan of polaroid. Someone works on a laptop and tablet drawing. They are selling art and have examples on the table in front of them.",
			caption: "Hard at work.",
		},
		{
			file: "sat-0191.jpg",
			alt: "A person sitting on a couch working on a moderately-sized remote-controlled plane.",
			caption: "Assembling another one.",
		},
		{
			file: "sat-0195.jpg",
			alt: "A small stream surrounded by bush.",
			caption: "Very near to the campsite is this stream.",
		},
		{
			file: "sat-0196.jpg",
			alt: "A small stream surrounded by bush. It runs slightly faster over rocks.",
			caption: "This looks fun to stand in!",
		},
		{
			file: "sat-0205.jpg",
			alt: "A person standing in a small stream. They're doing double peace signs but their face has a neutral expression.",
			caption: "They had fun I promise.",
		},
		{
			file: "sat-0212.jpg",
			alt: "A lawn surrounded by native bush.",
			caption: "The place was very well maintained!",
		},
		{
			file: "sat-0213.jpg",
			alt: "A treehouse made of sheet metal with a tire swing attached.",
			caption: "Who wants to get pushed on the swing?",
		},
		{
			file: "sat-0214.jpg",
			alt: "A large lawn with trees surrounding it. There is also a bench and a picnic table.",
			caption: "Somehow, none of us had a lunch out here.",
		},
		{
			file: "sat-0220.jpg",
			alt: "A rusted metal barrel surrounded by stones and benches to sit on, clearly used for a campfire.",
			caption: "Put Birch in the contraption.",
		},
		{
			file: "telegram_birch_2026-11-21_17-51.jpg",
			alt: "A car boot with at least nine bags of corn chips visible.",
			caption: "Furries get hungry.",
		},
		{
			file: "polaroid-m2.jpg",
			alt: "Scan of polaroid. Three people sit in front of a TV playing games, although the screen is not visible.",
			caption: "I believe some intense racing was taking place.",
		},
		{
			file: "sat-0246.jpg",
			alt: "Three people smiling at the camera during a party. Two people have beers. The person in the center has a fursuit head and paws on, while the one on the right has a black fox mask on.",
			caption: "The night party. Alcohol was consumed.",
		},
		{
			file: "sat-0248.jpg",
			alt: "Two people smiling during a party. Each are holding one light. The person on the right has a fursuit head and paws on.",
			caption: "We had glowsticks. They went anywhere and everywhere.",
		},
		{
			file: "telegram_hurd_2026-11-21_22-43.jpg",
			alt: "Multiple people standing around in a room lit only by a disco ball and glowsticks. Several are in partial fursuits.",
			caption: "Everyone was a little nervous at the start.",
		},
		{
			file: "sat-0256.jpg",
			alt: "Multiple people dancing in the dark at a party. A disco ball shines colours on the floor.",
			caption: "But once we started, the dance floor was active for an hour.",
		},
		{
			file: "polaroid-h3.jpg",
			alt: "Scan of polaroid. Three people in partial fursuits pose for the camera.",
			caption: "Suiters love the camera.",
		},
		{
			file: "polaroid-m1.jpg",
			alt: "Scan of polaroid. Someone sits at a laptop with a DJ station next to them. They are pointing to themself.",
			caption: "The master behind the stage.",
		},
		{
			file: "sat-0261.jpg",
			alt: "A person is smiling/grimacing at the camera. They hold up double peace signs.",
			caption: "Smile for the camera!",
		},
		{
			file: "sat-0263.jpg",
			alt: "Two people are lightly dancing. One holds two bright glowsticks. The other is in a red dragon fursuit head and paws.",
			caption: "Not everyone had the same energy as the others.",
		},
		{
			file: "polaroid-9.jpg",
			alt: "Scan of polaroid. People sit at a table. There are numerous bottles of various alcohols.",
			caption: "Everything from beer to whiskey.",
		},
		{
			file: "sat-0280.jpg",
			alt: "Someone DJs on a laptop and electronic record player. Two speakers surround them and lights illuminate them.",
			caption: dj,
		},
		{
			file: "sat-0285.jpg",
			alt: "A person in a fursuit head and paws shows off for the camera.",
			caption: "All the fursuits came out!",
		},
		{
			file: "sat-0290.jpg",
			alt: "Someone taking a selfie. Multiple rings of glowsticks hang in a chain from their neck.",
			caption: "The end of the night. Somehow, some people still had energy.",
		},
		{
			file: "sun-0300.jpg",
			alt: "Someone taking a selfie with sunblock on their face. Several people are applying some in the background.",
			caption: "Slip, Slop, Slap and Wrap!",
		},
		{
			file: "sun-0302.jpg",
			alt: "A town road with office buildings lining the sides.",
			caption: "The Waimate township is small yet just the right size.",
		},
		{
			file: "sun-0304.jpg",
			alt: "A small wood church on an overcast day.",
			caption: "Despite being a Sunday, none of us went inside.",
		},
		{
			file: "sun-0305.jpg",
			alt: "Three people pose in front of a questionably-AI Minecraft poster.",
			caption: "We couldn't tell if it was AI or just rain damage. Thoughts?",
		},
		{
			file: "telegram_cinnabar_2026-11-22_12-17.jpg",
			alt: "Two cars are parked on the side of the road. Several people stand around it, some of them walking across the road.",
			caption: "Some of us got a little lost.",
		},
		{
			file: "sun-0313.jpg",
			alt: 'A sign stating "Naylors Track". Below it is a sign saying "Keep your dog on a lead"',
			caption: "Many of us are dogs. We are now running from the law.",
		},
		{
			file: "sun-0320.jpg",
			alt: "A small bridge for cars and pedestrians.",
			caption: "Watch for cars!",
		},
		{
			file: "sun-0321.jpg",
			alt: "A dirt pathway through bush. A brown stream borders it on the left.",
			caption: "A really pretty and easy thirty-minute walk.",
		},
		{
			file: "sun-0325.jpg",
			alt: "A crowd of people hanging and talking on a bush walk. There are multiple painted birdhouses on the trees at eye-height.",
			caption: "They had several painted birdhouses for us to look at!",
		},
		{
			file: "sun-0327.jpg",
			alt: "A dirt road with grass on either side and a shallow stream running over it.",
			caption: "The end of the trail! Some people skimmed rocks on the stream.",
		},
		{
			file: "sun-horse-0334.jpg",
			alt: "A view of a small township on a large plain from high up. The ocean can just be seen in the distance.",
			caption: "The view from the White Horse lookout over Waimate.",
		},
		{
			file: "sun-horse-0336.jpg",
			alt: "A large white horse made of tiles placed on the side of the hill.",
			caption: white_horse,
		},
		{
			file: "sun-horse-0338.jpg",
			alt: "Multiple tall painted pillars surround a carved pou (Māori pillar)",
			caption: pou_kura,
		},
		{
			file: "sun-horse-6411.jpg",
			alt: "A group of people in various amounts of partial fursuits. In the background is the Waimate township.",
			caption: "Hello Waimate!",
		},
		{
			file: "sun-horse-6415.jpg",
			alt: "A group of people in various amounts of partial fursuits.",
			caption: "Everyone in their partials!",
		},
		{
			file: "sun-horse-6419.jpg",
			alt: "Three people are talking. Two have fursuit heads on, while one has ears and a tail. Someone offscreen is handing their paws to someone.",
			caption:
				"It was shockingly warm, especially after the walk earlier. Props to everyone with their heads on!",
		},
		{
			file: "sun-horse-6423.jpg",
			alt: "A person in a red dragon fursuit head, paws, and tail looks across the screen.",
			caption:
				"I was really tempted to edit this to have fire coming out their nose.",
		},
		{
			file: "sun-horse-0362.jpg",
			alt: "Multiple people are standing around looking towards the right of the screen. The person in the foreground has a black fox mask on, while someone in the background is in a partial suit.",
			caption: "And you'll never know what they were looking at. Ha ha!",
		},
		{
			file: "sun-horse-6426.jpg",
			alt: "Seven individuals look at the camera. Two have an animal mask over their face, two have ears on, one has paws on, and another has a tail.",
			caption: "The first therian meetup in Te Waipounamu (the South Island)!",
		},
		{
			file: "sun-horse-6445.jpg",
			alt: "Two people standing on top of a hill. One has a long tail and their arm around the other. The other person is mock choking the first person, who reacts accordingly.",
			caption: "One can only imagine next year will be fake boxing.",
		},
		{
			file: "sun-horse-6446.jpg",
			alt: "Approximately a dozen people walk around a picnic table on the side of a hill. Behind them are short plants and tall pine trees.",
			caption: "We had a picnic lunch.",
		},
		{
			file: "sun-horse-6460.jpg",
			alt: "Approximately 25 people stand in a lookout on the side of a hill waving at the camera. In the background are stretching plains.",
			caption: "Everyone's here! (almost)",
		},
		{
			file: "sun-horse-6464.jpg",
			alt: "Approximately 25 people stand in a lookout on the side of a hill. They are far away from the camera. In the background are stretching plains.",
			caption:
				"A couple dozen furries certainly feels like a lot on camp. Less so in a shot like this!",
		},
		{
			file: "sun-horse-6467.jpg",
			alt: "Approximately 25 people stand in a lookout on the side of a hill. It is zoomed out slightly too far to make out any features. In the background are cloudy skies.",
			caption:
				"We should've taken this at night with the southern cross in the background.",
		},
		{
			file: "sun-horse-6470.jpg",
			alt: "Approximately 25 people stand in a lookout on the side of a hill. In the background are cloudy skies.",
			caption: "Next year we hope you'll join us :3",
		},
		{
			file: "sun-horse-0368.jpg",
			alt: "Several people are exiting a lookout on the side of a hill. One person is waving at the camera.",
			caption:
				"Goodbye White Horse, hello pool that we didn't take pictures of!",
		},
		{
			file: "sun-0371.jpg",
			alt: "A group of people sit around a campfire at night.",
			caption: "There were fireworks too.",
		},
		{
			file: "polaroid-h2.jpg",
			alt: "Scan of polaroid. A selfie of two people smiling for the camera.",
			caption: "Chilling by the fire.",
		},
		{
			file: "telegram_lilac_2026-11-22_22-48.jpg",
			alt: "A selfie of a person pointing back at a large fire behind them, emulating the pointing soyjak face.",
			caption: '"6 7 awawawawawawa 6 7"',
		},
		{
			file: "telegram_cinnabar_2026-11-23_00-28.jpg",
			alt: "A person in a dragon partial fursuit stands in front of a large bonfire. Only their silhouette is visible.",
			caption: "ROOOAARRRRRR!!!!",
		},
		{
			file: "telegram_levi_2026-11-23_00-29.jpg",
			alt: "A person stands in front of a large bonfire, hands like claws. Only their silhouette is visible.",
			caption:
				"WARNING: Wolf Season! It will hunt you when it has the most aura.",
		},
		{
			file: "telegram_campbell_2026-11-23_00-42.jpg",
			alt: "Three people stand illuminated in orange by an offscreen fire. Two have fursuit heads on, one has their hands on their hips.",
			caption: "Watching the world burn.",
		},
		{
			file: "telegram_neuro-max_2026-11-23_00-45.jpg",
			alt: "Two people stand with an arm around the other, facing the camera. One is in a cowboy hat, the other in a wolf fursuit head. Behind them roars the tip of a fire.",
			caption: "Boys at the bonfire.",
		},
		{
			file: "mon-0478.jpg",
			alt: 'A whiteboard with 50 photos on it. It reads "Photo Wall. Please feel free to use the cameras on the coffee table and put the photos up here."',
			caption: "We had a film camera but only 50 pieces of film.",
		},
		{
			file: "mon-0488.jpg",
			alt: "A person in a dog hat with lanyards and badges covering their face.",
			caption: "That is not a staff member, nor a German shephard.",
		},
		{
			file: "mon-0493.jpg",
			alt: "Someone uses a brush to sweep things out the side door.",
			caption:
				"While the staff cleaned the public areas, campers cleaned up their bunks. Except this photographer.",
		},
		{
			file: "mon-0500.jpg",
			alt: "An empty hall with all the chairs and tables packed away. People are chilling on couches.",
			caption: "Packed up? Time to chill.",
		},
		{
			file: "mon-0505.jpg",
			alt: "A car boot is open and stuffed with various items.",
			caption: "Time to say goodbye.",
		},
		{
			file: "mon-0508.jpg",
			alt: "A whiteboard. Multiple fursonas as well as other work cover the bottom half.",
			caption:
				"The final state of the photo board, with some cute final additions.",
		},
		{
			file: "mon-0510.jpg",
			alt: "People sitting down at a table in a cafe waiting for food.",
			caption: "When's the food getting here?",
		},
		{
			file: "mon-0516.jpg",
			alt: 'A large brick building. Arched at the top are the words "Quinn\'s Arcade. 1906. Waimate".',
			caption:
				"Apparently this is a movie theatre now? Think they can seat 25?",
		},
		{
			file: "mon-0518.jpg",
			alt: "Multiple road signs cover the right side of the photo. The left is a building with a sign for Waimate Bakery.",
			caption:
				"What do you think the other patrons thought seeing 20 furries walking in?",
		},
		{
			file: "mon-0534.jpg",
			alt: "Someone sitting on a bench in the distance. They're playing dead.",
			caption: "Someone's exhausted!",
		},
		{
			file: "mon-0524.jpg",
			alt: "About 15 people sitting in a cafe looking at the camera.",
			caption: "See you next year!",
		},
	];
</script>

{#snippet link(href: string, content: string)}
	<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
	<a {href} target="_blank" rel="noopener noreferrer">
		{content}
	</a>
{/snippet}

{#snippet raz()}
	Razmus/Jasper ({@render link("https://t.me/Razmus_Star", "TG DMs")}) ({@render link(
		"https://vgen.co/Scheme-and-Scamper",
		"VGen"
	)})
{/snippet}

{#snippet logo()}
	<p>The wonderful logo drawn by {@render raz()}</p>
{/snippet}
{#snippet poster()}
	<p>
		The poster for the Summer camp drawn by {@render raz()}. The horse is a
		reference to the Waimate White Horse monument.
	</p>
{/snippet}
{#snippet sticker()}
	<p>
		A sticker designed by {@render raz()}. Everyone attending camp got one!
	</p>
{/snippet}
{#snippet logo_tall()}
	<p>
		A taller version of the logo, drawn by {@render raz()}.
	</p>
{/snippet}

{#snippet whare()}
	<p>
		The Waimate Meeting Place.
		{@render link(
			"https://www.waimate2gether.co.nz/meeting-place",
			"Visit the Waimate2gether website for more info."
		)}
	</p>
{/snippet}

{#snippet silo_art()}
	<p>
		The Waimate silo art!
		{@render link(
			"https://www.waimate.org.nz/silo-art",
			"Visit the Waimate website for more info."
		)}
	</p>
{/snippet}

{#snippet dealers_den()}
	<p>
		The dealer's den! Leftmost is Feitan of The Wolvin Den ({@render link(
			"https://t.me/wolvinden",
			"TG Channel"
		)}) ({@render link("https://x.com/Wolfo_Fei", "Twitter")}) ({@render link(
			"https://www.furaffinity.net/user/crownedwolfo",
			"FA"
		)}). Next to them selling prints is Antimony ({@render link(
			"https://t.me/antimonynzart",
			"TG Channel"
		)}) ({@render link(
			"https://bsky.app/profile/antimonynz.bsky.social",
			"Bsky"
		)}) ({@render link("https://www.furaffinity.net/user/antimonynz", "FA")}).
		The unmanned Scheme & Scamper table belongs to {@render raz()}
	</p>
{/snippet}

{#snippet dj()}
	<p>
		Can you believe the legend kept this up for two hours?! Hire them from their
		{@render link("https://bsky.app/profile/antikythena.bsky.social", "Bsky")}
		or their
		{@render link("https://www.youtube.com/@antikythena", "YouTube")}
	</p>
{/snippet}

{#snippet white_horse()}
	<p>
		The Waimate White Horse monument.
		{@render link(
			"https://www.waimate.org.nz/explore-all/the-white-horse",
			"Visit the Waimate website for more info."
		)}
	</p>
{/snippet}

{#snippet pou_kura()}
	<p>
		Pou kura (school poles) surrounding a pou from the Waihao Marae.
		{@render link(
			"https://www.waimate2gether.co.nz/pou-kura-landing-page",
			"Visit the Waimate2gether website for more info."
		)}
	</p>
{/snippet}
