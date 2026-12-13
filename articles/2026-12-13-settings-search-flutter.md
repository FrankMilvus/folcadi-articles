---
layout: post
title: "Settings search in Flutter: finding 'quiet hours' without four pages"
description: "How search over a Flutter settings page works: one shared index, English synonyms in translated builds, and results ranked by title and keyword."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-13-settings-search-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-13-settings-search-flutter.png
---

You know the setting exists. You saw it once, maybe while changing something
else. Now you need it again, and you are four pages deep in a settings screen
that keeps offering more settings: Notifications, Appearance, Motion, Privacy,
Calls. Was quiet hours under Notifications? Or did it move to Calls? You open
one page, scroll, open another, scroll back.

That is not a missing feature. It is a discovery problem. The setting was there
the whole time; finding it required knowing where it lived.

Settings now has a search button. Tap it, type a word you actually use —
"quiet", "dark", "font", "translate" — and the list below becomes the matching
settings. Tap a result and you land on the page that owns it.

## What you can do now

The Settings page has a search control in its usual floating corner. Tapping it
turns the header into a text field and swaps the list of pages for results. The
results update as you type.

A result tells you two things: the name of the setting, and the page it belongs
to. That second line matters. If you search "theme", you may get the Appearance
page and the theme control inside it. Both are valid answers; one takes you to
the page, the other takes you to the exact row.

There is a clear button inside the field, and you can close search without
losing your place: the back control in the header, the Escape key, or the
system back gesture all return you to the normal Settings list.

## The example that started it

Quiet hours is a good test case because it sounds like it belongs in two
places. It is a notification setting, but it is also about calls and about not
being disturbed. Someone looking for it might reasonably start on the
Notifications page, then try Calls, then give up and assume the app does not
have it.

Searching "quiet" finds it immediately. Searching "do not disturb" also finds
it, because that is another name people use for the same idea. Searching
"dnd" finds it too. None of those words need to appear in the visible label for
the search to work.

That is the point: the index stores the names people use, not just the names
the interface happens to display.

## Why a settings search is not just a text box

On a page with a handful of rows, a filter is easy: take the rows, match the
query against their titles, show what is left. Settings is harder for three
reasons.

**The searchable things are not all on the page.** The Settings page shows 13
top-level destinations. Most of the useful controls are one level down, inside
those pages. If the search only looked at the visible rows, it would only ever
find page names. It has to know about the individual settings too.

**The words users type are not the labels.** "Dark mode" is a common phrase;
the visible label may say "Theme". "DND" is a common abbreviation; the label
says "Quiet hours". A literal substring filter would miss both. The index needs
synonyms.

**The app is translated.** The interface can be in Arabic, German, Spanish,
French, Hindi, Indonesian, Korean, Portuguese, Russian or Chinese. A translated
label is correct for that locale, but someone may still search using the
English name they learned, or a common English shorthand. Search that only
matches the localized title breaks the moment the language changes.

## How the matching works

Every word in the query must appear somewhere in the result. Type "dark mode"
and an entry has to contain both "dark" and "mode" — in its title, in its
summary, or in its keyword list. That sounds strict, and it is deliberately so:
if anything could match on any one word, a two-word query would return half the
app.

Where a word matches changes the order:

1. An exact title match comes first.
2. A title that starts with the query comes next.
3. A title that contains the query follows.
4. A keyword-only match comes after those.

Page rows win ties against a single setting on that page. If you search a word
that names a page and also appears in dozens of settings inside it, you probably
want the page first, not a list of every control.

The result also keeps its two-line shape. A single setting shows its parent
page underneath as a breadcrumb. That breadcrumb is shown but not searched, so
searching for "Notifications" does not return every notification control; it
returns the page, plus the specific controls whose own names match.

## Search that does not fight the back button

A search field changes what the back action means. Normally, back leaves
Settings. While search is open, back should close search first, because
otherwise one press throws away the whole page you were working in.

Search claims the back action while it is open, and releases it when it closes.
The same claim makes Escape close the field before the app treats Escape as
"leave this page". The header's own back control follows the same rule, so all
three gestures agree.

The field also stays put while you scroll. Settings normally hides its floating
header as the list moves; while you are searching, the field is the thing you
are using, so it stays pinned.

If you use a keyboard, the result list is a normal keyboard list: move through
results with the same keys you use elsewhere in the app, and open one with
Enter. Pointer users tap.

## What this does not do

Search is a shortcut, not a replacement for the pages. It does not reorder the
settings or hide anything from someone who prefers browsing. The normal list is
still built from the same source of truth, in the same order.

It also does not search arbitrary text inside a settings page — not every
paragraph of explanatory copy. It searches the titles, summaries and known
synonyms of actual settings. Searching for a sentence you remember reading is
still a job for the eye.

Finally, the first release added a small number of interface strings in
English only. Those are queued for the next translation pass, so speakers of
other languages may see a search label in English for a short while. The
results themselves already work across locales because the synonym list is
English and the localized titles are still searched.

## FAQ

### Can I search for a setting by an abbreviation?

Often, yes. The index carries common alternatives such as "DND" for quiet
hours, "dark" for theme, and "hotkeys" for shortcuts. The abbreviation does not
need to appear in the visible label.

### Why does a result open a page instead of the exact control?

Some settings live in their own dedicated page, and opening that page is more
useful than trying to scroll to a particular row. Others live inside a larger
page, so the result opens the parent page and leaves you at the right place. In
both cases the result's second line tells you where you are going.

### Does search work in my language?

Yes. The visible titles are localized, and search matches them. The English
keyword list is an extra layer, so English terms still work when the interface
is in another language.

### What happens if nothing matches?

You get a short empty state that suggests trying another word, instead of a
blank page that looks broken. Clearing the field brings the normal list back.

### Can I use the keyboard?

Yes. Results behave like the app's other lists: move the selection, press Enter
to open. Escape closes search before it closes Settings.

## For developers

The implementation is intentionally small: an index, a scorer, and one header
that can swap its title for a field.

### One index, two consumers

The important structural decision is that the normal Settings rows and the
search results are built from the same list. A page entry carries the icon,
localized title, localized subtitle, English keywords, and a builder for the
page it opens. The Settings page reads that list to render its rows; search
reads the same list to produce results. A title cannot drift from its search
entry because there is only one title.

The index adds entries for individual settings on top of the 13 page entries.
At the time of writing that is about 45 controls: theme, quiet hours, text
size, translation engine, privacy levels, call ringtone, and so on. Each one
points at the page that owns it.

Three entry kinds cover the cases:

- **page** — a top-level Settings row; its summary is searchable.
- **setting** — a control inside a page; its subtitle is a breadcrumb and is
  deliberately excluded from the search text.
- **action** — a row that runs something instead of opening a page, such as a
  destructive action.

### The matcher

The matcher normalizes case and collapses whitespace, then requires every token
to appear in the entry's searchable text. A simplified version:

```dart
final tokens = normalize(query).split(' ');
for (final entry in entries) {
  final haystack = normalize(entry.searchText);
  if (!tokens.every(haystack.contains)) continue;

  // Score the title first, then keywords.
  // Exact title > title prefix > title contains > keyword hit.
  // Page entries get a small tie-break bonus over their children.
}
```

Scoring is deliberately simple and explainable. Exact and prefix title matches
score highest, plain title matches next, keyword hits last; page entries get a
small bonus so a page beats an individual control when the score would
otherwise tie. The original insertion order breaks any remaining tie, which
keeps the result stable across keystrokes instead of shuffling equal results.

The search text for a page entry is `title + subtitle + keywords`. For a single
setting it is `title + keywords` only. That asymmetry is what stops a page name
from matching every control inside it.

### The header swap

The shared settings subpage scaffold gained three optional pieces:

- a `titleWidget`, so the header can render an inline field where the icon and
  title pill normally sit;
- a floating action button slot, lifted clear of the navigation dock;
- an auto-hide override, so the header can stay pinned while search is open.

The field reuses the app's filled, borderless search treatment. One Flutter
detail is worth calling out: the theme's global input decoration can draw a
focused outline around just the text area, which looks like a second, smaller
pill inside the header. The field explicitly disables those borders rather than
trying to restyle the theme globally.

### Escape and the keyboard cursor

Search registers an Escape claim while it is open. The app's shortcut layer
drains that claim before it hides the keyboard or pops the route, so Escape
closes search instead of leaving Settings. The same mechanism is used by the
emoji strip and the voice-note bar.

The result list is driven by the existing keyboard list cursor. That gives
J/K movement and Enter activation without a second navigation implementation,
and it keeps the visual cursor consistent with the rest of the app.

### Tests

The widget tests cover the parts that are easy to break later:

- the index includes all 13 top-level pages;
- a leaf setting ranks above its parent page;
- an English synonym finds a translated title;
- every token must match;
- an empty query returns nothing;
- the search control opens a field and filters the list;
- a no-match query shows the empty state;
- the header back control restores the list;
- the in-field clear empties the query;
- system back closes search without leaving Settings.

### Trade-offs

- **English keywords are a maintenance cost.** They are what make "dark mode"
  and "DND" work in translated builds, but every new setting needs a sensible
  keyword list. Missing keywords degrade discovery without breaking anything.
- **Strict token matching is a choice.** It avoids flooding, but it also means
  a typo returns nothing. A fuzzy fallback would help misspellings at the cost
  of noisier results; the empty state is the current compromise.
- **The index is in memory.** At this size that is the simplest and fastest
  option. If settings grew into the hundreds, a precomputed normalized string
  per entry would be the next step.
- **Search does not replace information architecture.** It helps people who
  know roughly what they want. People who do not know the name of a setting
  still browse, which is why the normal pages stay unchanged.
