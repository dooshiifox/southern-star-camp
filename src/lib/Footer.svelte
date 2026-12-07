<script lang="ts">
	import GithubIcon from "~icons/feather/github";
	import PawIcon from "~icons/f7/paw";
	import MailIcon from "~icons/feather/mail";
	import TelegramIcon from "~icons/mdi/telegram";
	import MessageIcon from "~icons/feather/message-circle";
</script>

<footer class="text-body text-sm">
	<div class="contact">
		<a href="mailto:scheme-and-scamper@proton.me" class="link">
			<MailIcon class="text-xs" />
			Email the Organiser
		</a>

		<a
			href="https://t.me/+pLzdRqTg3Rg3ZmIx"
			target="_blank"
			rel="noopener noreferrer"
			class="link"
		>
			<TelegramIcon class="text-xs" />
			Announcements Channel
		</a>

		<a
			href="https://t.me/+ZAvDpzrZSDY4ZWFh"
			target="_blank"
			rel="noopener noreferrer"
			class="link"
		>
			<MessageIcon class="text-xs" />
			Chatroom
		</a>
	</div>

	<div class="code">
		<p class="text-subtle text-sm">Southern Star Camp 2026</p>

		<a
			href="https://github.com/dooshiifox/southern-star-camp"
			target="_blank"
			rel="noopener noreferrer"
			class="link subtle-link"
		>
			<GithubIcon class="text-xs" />
			Source Code
		</a>

		<a
			href="https://github.com/dooshiifox"
			target="_blank"
			rel="noopener noreferrer"
			class="link subtle-link"
		>
			<PawIcon class="text-xs" />
			<span>Developed by @dooshii</span>
		</a>
	</div>
</footer>

<style>
	footer {
		background-color: var(--bg-highlight);
		display: flex;
		flex-direction: column;
		gap: 2rem;
		padding: 2rem 3rem;

		div {
			display: flex;
			flex-direction: column;
			gap: 0.5rem;
		}

		.link {
			display: flex;
			flex-direction: row;
			gap: 0.75rem;
			align-items: center;
			text-decoration: none;
		}

		@media screen and (width >= 640px) {
			flex-direction: row;
			justify-content: space-between;
			gap: 3rem;
			padding: 2rem 4rem;

			.contact {
				order: 1;
			}
			.code {
				order: 2;
			}
		}
	}
</style>
