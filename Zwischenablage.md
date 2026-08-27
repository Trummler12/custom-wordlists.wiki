## Reddit Post

Title: "Build your own Custom Wordlists! [COMMUNITY-DRIVEN PROJECT]"

Just recently, I've discovered that skribbl.io allows you to use **Custom words**;  
I've instantly searched for "Scribbl.io Wordlist" and found this neat Reddit Post titled "[German wordlist / Deutsche Wörterliste](https://www.reddit.com/r/skribbl/comments/ia6ovy/german_wordlist_deutsche_w%C3%B6rterliste/?show=original)";  
But then I wondered: Why **limit ourselves** to only 1 Generation of Pokémon? Also, can't the other lists also be considered _at least_ as **incomplete** depending on how familiar you are with the respective topic?  
Pretty much all Lists I've found also face similar problems, and most of them are **scattered all across Reddit** and/or pretty hard to find in addition to that;

Okay, Lists to be as complete as possible is a neat goal, but what about **casual people** who may only know the *most popular* terms within a Topic?  
And what about **different languages**?  

I'd now like to present you the results of ^these and _lots_ of other questions that followed:

# [trummler12.github.io/custom-wordlists](http://trummler12.github.io/custom-wordlists/)

You can:  
✅ Select your Language[1], ✅ Select a _seperate_ Language for UI  
✅ Select Topics you'd like to add  
✅ Configure how deep a Topic shall go (ruler)  
⚠️ See how many chars have been used so far (Skribbl has a limit of 20k)  
✅ Copy the list you've put together and use it in your private lobby!  
✅✅ And a growing number of local and other niche customization options

[1] Currently supporting _up to_ 8 languages, but more languages may be added soon - see [our Language Roadmap](https://github.com/Trummler12/custom-wordlists/blob/main/docs/Language-Roadmap.md) (Please note that parts of our Documentation _may_ lack behind a little)

# [Progress so far](https://github.com/Trummler12/custom-wordlists/blob/main/docs/Topic-Progress.md)

(**Recommended**) Topics ready to use:
✅ Chemical Elements  
✅ Continents & Plates; Languages; **Countries**; **Capitals**  
✅ League of Legends Champions; **Pokémon (Gens 1-9)**, Items, Moves  
☑️ South Park Characters (EN, DE only)

# Next Up

The answer to the question "Which topic(s) will be added next?" depends heavily on **how structured** the **data** is that's available from any source material;  
Let's look at examples to understand what I mean:  
- **Countries**, **Capitals** and most other **Geographic Data** can easily be accessed in a **well-structured form**; Examples: [Wikidata](https://www.wikidata.org/wiki/Q11750) (semi-structured), [umpirski](https://github.com/umpirsky/country-list) or in the best case something like [geonames.org](https://www.geonames.org/countries/), since its API response can super easily be stored in a wonderful [singular .json file](https://github.com/Trummler12/custom-wordlists/blob/main/data-raw/geography/countries/geonames-names.json) with nothing but unambiguously ties all the way through - from the Country's unique Code down to different _Variants_ within a Language; With one Script for the [Dump](https://github.com/Trummler12/custom-wordlists/blob/main/scripts/geography/dump-geonames.mjs) and one for the [Build](https://github.com/Trummler12/custom-wordlists/blob/main/scripts/geography/build-country-data.mjs), such a Dataset can be transformed into a [fully supported Topic](https://github.com/Trummler12/custom-wordlists/blob/main/data/topics/geography/human/north-america/countries.json) with **only a fraction of the work & time** needed otherwise. => With the exception of _hints to possible Data Sources_ for a new Topic (see Contribution below), cases like these can **exclusively be handled by maintainers** like me.  
- Characters in **South Park**, **Dragon Ball** or **Marcel/DC** on the other hand often **lack any identifiers** which would allow a Script to tie a Language (Variant) to the specific Character; This is why Topics like these can only be **built & maintained by hand** and therefore heavily depend on **Community Contributions** (see below)

## My next Steps

In the Course of [PR #35](https://github.com/Trummler12/custom-wordlists/pull/35), I've planned to:
- start to submit [missing entries](https://github.com/Trummler12/custom-wordlists/blob/data/geonames_cleanup/data-raw/geography/geonames-gaps.md) to GeoNames so I can then purge the old outclassed [Wikidata](https://www.wikidata.org/wiki/Q11750) Dumps (NOTE: this however may be a task I'd be more than happy to see volunteers take on)
- Clean up the Codebase from Scripts and other parts that aren't used anymore
- Look out for Code simplifications & quickly implemented improvements to the UI
- Maybe evaluate whether it might be reasonable to move back to Wikidata since it's _said_ to have WAY better data (and especially language) Coverage than GeoNames; Also, the GeoNames Forum had its last Forum Post greenlit by Moderators back in December 2025

**Topics I'll add next:**
- Subdivisions & Sub-Capitals
- Cities
- Oceans & Seas, Lakes, Rivers, Mountains



The answer to this question depends heavily on how well-organized the data structure is that is available from the source material;



It's important to note this Project is still in a **Proof of Concept** state;  
**Decently completed Lists** are currently limited to:  
**South Park** (DE, EN), League of Legends Champions and Chemical Elements, while Pokémon (Pokémon) *are* already complete when it comes to their English & German entries, but completely lack 'Fame Groups' that allowed you to only add the most well-known 'Casual-Friendly' specimens

And this is where I need your help! Putting together those list, especially when you also have to assign each entry a reasonable 'Fame Group' to live in, is extremely tideous - but less so when we work together as a community!

## How can I contribute?

The best *passive* way to contribute is to share this Post and maybe give it some (positive) retention so it stays in "popular" a little longer; The best *active* way to contribute is to [open an Issue on GitHub](https://github.com/Trummler12/custom-wordlists/issues/new) where you can share & describe whatever your issue is:

* be it a simple Spelling Correction, a "Hey, here's a neat List I've found you might adopt" or an idea for our [TODO list](https://github.com/Trummler12/custom-wordlists/issues/16);  
* In case it's a whole new (or reworked) Word List you're proposing, please try to follow the [format of our example](https://github.com/Trummler12/custom-wordlists/issues/17) so we can transform the list to an insertable format as comfortable as possible; 'Fame Groups' need to be clear, 1 Word per line (1 Word may have multiple localisations, all go onto the same line; Same for other variants as used for South Park), and Delimiters aren't allowed to also be part of any word in order to avoid accidental in-word splits that then need to be fixed - otherwise, wither ",", ";", "/" or "|" are viable as long as they're consistent throughout.

Other inspiration:
https://www.reddit.com/r/leagueoflegends/comments/tyuybc/my_comprehensive_league_of_legends_skribblio_word/
https://www.reddit.com/r/VALORANT/comments/lv2bpg/valorant_skribbleio_word_list/
https://www.reddit.com/r/HonkaiStarRail/comments/1f607lc/skribblio_list_for_hsr/
https://www.reddit.com/r/skribbl/comments/1k80thv/skribbl_word_list/
https://gist.github.com/rahatarmanahmed/f1f7de61fdcd57511c28ab6a62211072
https://www.reddit.com/r/DotA2/comments/1kwijh0/dota_2_wordlist_for_skribblio_updated_to_739/