---
title: "Goodbye side navigation (or, Why we're not changing things just for the sake of it)"
excerpt: This week we launched AntennaPod 3.13 with a big change; bottom navigation enabled for everyone.
date: "2026-11-29 20:00:00"
image: "2026/goodbye-side-navigation.png"
author: keunes
layout: blog
category: Project update
guid: 30d40ae9-4447-45ac-a14e-2824c96a2688
---

{: .lead}
This week we launched AntennaPod 3.13 with a big change: bottom navigation enabled for everyone. Some users reached out to let us know that they don't like us changing the UI.

First of all: we're not changing what ain't broken. And we're not changing things just for the sake of it. But there are some legitimate questions to ask about this change. So let us try to answer them.

## Why did you introduce bottom navigation in the first place?

We didn't introduce it overnight - it's been under discussion since 2020. Back in the day, **smartphone screens started to get larger**. When holding the phone in one hand, it was no longer possible to reach key screens like Subscriptions or Queue.

We got a request to keep the top items in the side navigation accessible… and not just that: [a user suggested to add a spacer at the top of the menu](https://forum.antennapod.org/t/add-spacer-on-top-of-the-hamburger-menu-for-easier-access/127). We had already tried, and found it ugly and a waste of screen real estate. Least worst alternative? Bottom navigation.

## You only made this change to avoid some padding?!

That user request kicked things off. But there were a few other reasons that made us consider it:

* It makes it easier to find your way around. No more need to first swipe or tap to open a menu to open your desired screen. (In user testing, people overlooked the side navigation and got stuck figuring out how to even get to the other screens. Both the [Home screen](https://antennapod.org/blog/2023/05/introducing-the-home-screen) we introduced in 2023 and bottom navigation let you jump to screens like without opening the side navigation.)
* It makes the app easier to use if you enabled [Gesture navigation](https://www.androidcentral.com/how-to-android-navigation-gestures#:~:text=If%20you%20don%27t%20get%20the%20gesture%20just%20right%2C%20you%20end%20up%20going%20back%20instead%20of%20opening%20the%20menu) in Android. No more accidental jumping back to a previous screen when you want to open the menu.
* It shows you at a glance how many episodes you have in your inbox. No more opening the side menu in order to see how far you're behind on new content.

## Why did you change to something that's objectively uglier?

As the saying goes: [there's no accounting for taste](https://en.wiktionary.org/wiki/there%27s_no_accounting_for_taste#Translations). [Several](https://github.com/AntennaPod/AntennaPod/issues/4376) [rounds](https://forum.antennapod.org/t/the-case-against-bottomnavigation/4061) of [brainstorming](https://forum.antennapod.org/t/brainstorming-bottom-navigation-for-bigger-screens/774) took place since the first request to refine the idea. And user feedback was followed up ([1](https://forum.antennapod.org/t/bottom-navigation-feedback/6277), [2](https://forum.antennapod.org/t/bottom-navigation-enhancements-improvements/5720), [3](https://forum.antennapod.org/t/bottom-navigation-feedback-2/8147), [4](https://forum.antennapod.org/t/side-navigation/9361)).

Also: we didn't want our UI to stay behind and look outdated compared to the rest. Bottom navigation isn't new at all: Google added it to its [Material Design](https://m3.material.io/components/navigation-bar/overview) guidelines back in 2016, and many apps have adopted it since. Mozilla's Firefox for Android, for example, moved its address bar to the bottom of the screen in August 2020 (also to make it reachable with one hand on big phones).

So we're actually late to the party. Google has since gone a step further: in 2025 it deprecated traditional side navigation.

## Can't you keep both side and bottom navigation?

Technically, anything is possible. But each part of the app requires maintenance. If we keep side navigation that's double work, because we're effectively maintaining two navigation styles at the same time.

We'd need to remember to edit side navigation code if we tweak the bottom menu, for example when addressing a request to enable changing the order of menu items. We'd need to check if side navigation still works after changing something seemingly unrelated, for example when introducing filters on the subscriptions screen.

It's not just hypothetical: we recently had to apply a duct-tape fix to avoid app content showing behind the Android navigation buttons (on phones that still have those instead of gesture navigation) because of side navigation ([#8156](https://github.com/AntennaPod/AntennaPod/pull/8156)).

And the thing is, we only have a small core team with three volunteers: 1 developer, 1 project support/functional analyst and 1 translations coordinator. We work on AntennaPod in our free time, and there's a lot to do: from keeping up with Google's requirements and fixing bugs to improving user experience and addressing feature requests of your fellow users (and there's _[a lot](https://github.com/AntennaPod/AntennaPod/issues)_). Any minute spent on sidebar navigation can't be spent on the rest.

Plus, we maintain this open source app for fun, not for profit. Maintaining duplicate functionality is not fun.

## Am I the only one to hate this?

Pretty much, yes. Most users have already been moved over and accepted it gracefully (or silently jumped ship).

We first introduced bottom navigation, behind a setting, in December 2024 in version 3.6 ([#7176](https://github.com/AntennaPod/AntennaPod/pull/7176)). Since then, we enabled it in stages for different groups:

1. Beta 3 of version 3.7 (February 2025) enabled it for all beta users ([#7663](https://github.com/AntennaPod/AntennaPod/pull/7663))
2. Version 3.8 (April 2025) made it the default for new users ([#7727](https://github.com/AntennaPod/AntennaPod/pull/7727))
3. Version 3.11 (January 2026) enabled it for users who never touched the setting ([#8158](https://github.com/AntennaPod/AntennaPod/pull/8158))
4. Now, in version 3.13 (November 2026) we've enabled it for all existing users, even those who had disabled bottom navigation at some point ([#8808](https://github.com/AntennaPod/AntennaPod/pull/8808))

If you're reading this, you're probably in that last group. So far we've counted about a dozen folks who complained to us via Google Play reviews and our forum. Compare that to the reactions when version 3.11 switched most existing users over: lots of [positive](https://social.coop/@Eliot_L/115897075003610427) feedback on Mastodon and in reviews, with people noting that AntennaPod finally looked modern.

## How can I now get to the subscriptions list quickly?!
We've got a few options for you:

* In the app settings, set the 'Default page' to Subscriptions. Now your list is just a few back taps or swipes away: it'll show before the app exits.
* Give bottom navigation a try and put the Subscriptions screen at the center of it. Just tap the three dots and then 'Customize navigation' to adjust it to your liking.
* Prefer the compact look of the side menu? On the Subscriptions screen, open the menu at the top, go to 'Number of columns' and choose 'List' to show your subscriptions as a list instead of a grid.

## For real, how do I turn this off?
Go to AntennaPod settings > User interface, and switch off 'Bottom navigation'.

But, honestly: just try it out for a week or two. Believe us when we say you'll get used to it in two weeks. We had the same.

And just so you know: the next step will be to remove the side navigation completely, as [affected users are notified in the app](https://fosstodon.org/@joeress@mastodon.social/117651773091051996). If you still absolutely want side navigation, you should turn off automatic app updates in your app store. We don't know exactly when that'll happen, so you can still update manually until then. Just make sure to read the release notes in Google Play or F-Droid before you update.

AntennaPod does not depend on a central server and we only increase the minimum Android version if really needed, so your app will continue working for a long, long time.

## Where can I tell you how stupid this is?
We welcome all feedback. Preferably constructive improvement suggestions that make bottom navigation acceptable for you. Others have already suggested making the stacked bottom navigation and mini-player feel less bulky, and requested more sorting options on the subscriptions screen. [Feel free to chip in on our forum](https://forum.antennapod.org/t/side-navigation/9361).

We'll definitely look into those suggestions. So even if it's not for you today, it may well be worth another try later.
