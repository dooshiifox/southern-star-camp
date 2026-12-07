<script lang="ts">
	import GithubIcon from "~icons/feather/github";
	import PawIcon from "~icons/f7/paw";
	import MailIcon from "~icons/feather/mail";
	import TelegramIcon from "~icons/mdi/telegram";
	import MessageIcon from "~icons/feather/message-circle";
	import type { LayoutProps } from "./$types";
	import "../style.css";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Southern Star Camp</title>
</svelte:head>

{@render children()}

<footer class="text-body text-sm">
	<div>
		<p class="text-subtle text-xs">Southern Star Camp 2026</p>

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

	<div>
		<a href="mailto:scheme-and-scamper@proton.me" class="link">
			<MailIcon class="text-xs" />
			Email Organiser
		</a>

		<a
			href="https://t.me/+pLzdRqTg3Rg3ZmIx"
			target="_blank"
			rel="noopener noreferrer"
			class="link"
		>
			<TelegramIcon class="text-xs" />
			Telegram Announcements
		</a>

		<a
			href="https://t.me/+ZAvDpzrZSDY4ZWFh"
			target="_blank"
			rel="noopener noreferrer"
			class="link"
		>
			<MessageIcon class="text-xs" />
			Telegram Chatroom
		</a>
	</div>
</footer>

<style>
	footer {
		background-color: var(--bg-highlight);
		display: flex;
		flex-direction: row;
		justify-content: space-between;
		gap: 3rem;
		padding-block: 2rem;
		padding-inline: 4rem;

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
	}
</style>
