<script lang="ts">
	import MailIcon from "~icons/feather/mail";
	import TelegramIcon from "~icons/mdi/telegram";
</script>

<div class="signup text-body">
	<p class="text-center">Excited for the next Southern Star Camp?</p>
	<h3 class="text-center">Join the Telegram channel!</h3>

	<div class="telegram-channels">
		<a
			href="https://t.me/+pLzdRqTg3Rg3ZmIx"
			target="_blank"
			rel="noopener noreferrer"
		>
			Announcements
		</a>
		<a
			href="https://t.me/+ZAvDpzrZSDY4ZWFh"
			target="_blank"
			rel="noopener noreferrer"
		>
			Chatroom
		</a>
	</div>

	<div class="message-organiser text-sm">
		<p class="text-center text-sm">Alternatively, message the organiser</p>
		<a
			href="mailto:scheme-and-scamper@proton.me"
			target="_blank"
			rel="noopener noreferrer"
			class="text-no-break"
		>
			<MailIcon class="text-xs" />
			scheme-and-scamper@proton.me
		</a>
		<a
			href="https://t.me/Razmus_star"
			target="_blank"
			rel="noopener noreferrer"
		>
			<TelegramIcon class="text-xs" />
			@Razmus_star
		</a>
	</div>
</div>

<style>
	.signup {
		background: var(--primary);
		width: 100%;
		max-width: 40rem;
		padding: 1rem 1.5rem;
		margin-inline: auto;

		.telegram-channels {
			margin-top: 1.5rem;
			display: flex;
			flex-direction: column;
			gap: 0.5rem 2rem;

			a {
				background: var(--bg);
				color: var(--text);
				text-decoration: none;
				padding: 1rem 2rem;
				flex: 1;
				text-align: center;

				&:hover {
					color: var(--primary);
					background: var(--bg-highlight);
				}
			}
		}

		.message-organiser {
			margin-top: 2rem;
			display: flex;
			flex-direction: column;
			align-items: center;
			gap: 0.25rem;

			a {
				display: flex;
				flex-direction: row;
				gap: 1rem;
				color: var(--bg);
				align-items: center;
			}
		}

		@media screen and (width >= 640px) {
			padding: 2rem 4rem;
			.telegram-channels {
				flex-direction: row;
			}
		}
	}
</style>
