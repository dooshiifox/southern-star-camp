<script module lang="ts">
	import type { Snippet } from "svelte";

	export const FILES: ReadonlyArray<{
		file: `${string}.${"jpg" | "jpeg" | "png" | "webp"}`;
		alt: string;
		caption: string | Snippet;
	}> = [
		{
			file: "logo.png",
			alt: 'Digital art. A starry background with a constellation of a paw in the center. Around it are the words "Southern Star Summer Camp"',
			caption: "The wonderful logo drawn by @Razmus_star",
		},
		{
			file: "poster.jpg",
			alt: "Digital art. Four furries sit around a campfire. One, a warthog, points to the starry sky, where a constellation of a paw and the southern cross can be seen.",
			caption:
				"The poster for the Summer camp drawn by @Razmus_star. The horse is a reference to the Waimate White Horse",
		},
		{
			file: "sticker-color.png",
			alt: 'Digital art. A circular design. Around the outside are the the words "Southern Star Summer Camp". In the middle is a tree with a paw on it and "2026"',
			caption:
				"A sticker designed by @Razmus_star. Everyone attending camp got one!",
		},
		{
			file: "badge-camper.png",
			alt: 'A black and white badge. Swirling artwork covers the top two-thirds, while the bottom reads "Camper. Southern Star Summer Camp 2026"',
			caption:
				"The badge for all campers at the event. Everyone attending camp got one, but we weren't made to wear it.",
		},
		{
			file: "badge-staff.png",
			alt: 'A black and red badge. Swirling artwork covers the top two-thirds, while the bottom reads "Staff. Southern Star Summer Camp 2026"',
			caption:
				"The badge worn by all staff at the event. It was always easy to find someone who knew their stuff!",
		},
		{
			file: "logo-large.png",
			alt: "Digital art. A starry background with a constellation of a paw in the center.",
			caption: "A taller version of the logo drawn by @Razmus_star",
		},
		{
			file: "fri-0010.jpg",
			alt: "Two people lean against each other inside a builing. One is doing a peace sign.",
			caption: "The first picture taken on camp!",
		},
		{
			file: "fri-0011.jpg",
			alt: "A half-eaten slice of cake sits on a short metal pole outside.",
			caption: "Are you sure you still wanna eat that?",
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
			file: "fri-0063.jpg",
			alt: "Someone standing whilst holding an iPad and a cup. The screen shows a stylised drawing of a warthog.",
			caption: "Camps are exhausting. Gotta stay awake somehow!",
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
			file: "fri-0146.jpg",
			alt: "A nighttime shot of part of the camp building. It's hard to see much.",
			caption: "Goodnight camp!",
		},
		{ file: "sat-0148.jpg", alt: "", caption: "" },
		{ file: "sat-0153.jpg", alt: "", caption: "" },
		{ file: "sat-0161.jpg", alt: "", caption: "" },
		{ file: "sat-0169.jpg", alt: "", caption: "" },
		{ file: "sat-0172.jpg", alt: "", caption: "" },
		{ file: "sat-0173.jpg", alt: "", caption: "" },
		{ file: "sat-0177.jpg", alt: "", caption: "" },
		{ file: "sat-0186.jpg", alt: "", caption: "" },
		{ file: "sat-0187.jpg", alt: "", caption: "" },
		{ file: "sat-0191.jpg", alt: "", caption: "" },
		{ file: "sat-0195.jpg", alt: "", caption: "" },
		{ file: "sat-0196.jpg", alt: "", caption: "" },
		{ file: "sat-0205.jpg", alt: "", caption: "" },
		{ file: "sat-0212.jpg", alt: "", caption: "" },
		{ file: "sat-0213.jpg", alt: "", caption: "" },
		{ file: "sat-0214.jpg", alt: "", caption: "" },
		{ file: "sat-0220.jpg", alt: "", caption: "" },
		{ file: "sat-0222.jpg", alt: "", caption: "" },
		{ file: "sat-0246.jpg", alt: "", caption: "" },
		{ file: "sat-0248.jpg", alt: "", caption: "" },
		{ file: "sat-0256.jpg", alt: "", caption: "" },
		{ file: "sat-0261.jpg", alt: "", caption: "" },
		{ file: "sat-0263.jpg", alt: "", caption: "" },
		{ file: "sat-0280.jpg", alt: "", caption: "" },
		{ file: "sat-0285.jpg", alt: "", caption: "" },
		{ file: "sat-0290.jpg", alt: "", caption: "" },
		{ file: "sun-0300.jpg", alt: "", caption: "" },
		{ file: "sun-0302.jpg", alt: "", caption: "" },
		{ file: "sun-0304.jpg", alt: "", caption: "" },
		{ file: "sun-0305.jpg", alt: "", caption: "" },
		{ file: "sun-0313.jpg", alt: "", caption: "" },
		{ file: "sun-0320.jpg", alt: "", caption: "" },
		{ file: "sun-0321.jpg", alt: "", caption: "" },
		{ file: "sun-0325.jpg", alt: "", caption: "" },
		{ file: "sun-0327.jpg", alt: "", caption: "" },
		{ file: "sun-horse-0334.jpg", alt: "", caption: "" },
		{ file: "sun-horse-0336.jpg", alt: "", caption: "" },
		{ file: "sun-horse-0338.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6411.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6415.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6419.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6423.jpg", alt: "", caption: "" },
		{ file: "sun-horse-0362.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6426.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6445.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6446.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6460.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6464.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6467.jpg", alt: "", caption: "" },
		{ file: "sun-horse-6470.jpg", alt: "", caption: "" },
		{ file: "sun-horse-0368.jpg", alt: "", caption: "" },
		{ file: "sun-0371.jpg", alt: "", caption: "" },
		{ file: "mon-0478.jpg", alt: "", caption: "" },
		{ file: "mon-0488.jpg", alt: "", caption: "" },
		{ file: "mon-0493.jpg", alt: "", caption: "" },
		{ file: "mon-0500.jpg", alt: "", caption: "" },
		{ file: "mon-0505.jpg", alt: "", caption: "" },
		{ file: "mon-0508.jpg", alt: "", caption: "" },
		{ file: "mon-0510.jpg", alt: "", caption: "" },
		{ file: "mon-0516.jpg", alt: "", caption: "" },
		{ file: "mon-0518.jpg", alt: "", caption: "" },
		{ file: "mon-0524.jpg", alt: "", caption: "" },
		{ file: "mon-0534.jpg", alt: "", caption: "" },
	];
</script>
