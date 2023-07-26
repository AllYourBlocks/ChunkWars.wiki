Welcome to the ChunkWars wiki

THIS IS A WORK IN PROGRESS

This wiki is currently serving as a location to dump and gather all relevant information relating to Chunk Wars, from various sources, including my development notes, balance thoughts and conversations, and temporary info from the Minecraft wiki. All this information will be rewritten from scratch before final version.


Wiki is in UK English, Minecraft items are in US English


| Test Table |          |          |   |   |
|------------|----------|----------|---|---|
|            | Column 1 | Column 2 |   |   |
| Row 1      |          |          |   |   |
| Row 2      |          |          |   |   |
| <details> <summary>Test</summary> 1 - test  2 - test  3 - test </details>           |          |          |   |   |
|            |          |          |   |   |




<details>
<summary>Hidden Table  </summary>

| Inside a Collapsed Section |   |   |
|----------------------------|---|---|
| Row 1                      |   |   |
| Row 2                      |   |   |
| Row 3                      |   |   |
|                            |   |   |
|                            |   |   |

</details>







<details>
<summary>Test</summary>

1 - test  
2 - test  
3 - test
</details>



<details>
<summary>Test 2</summary>

1 - test

2 - test

3 - test
</details>






- [x] Completed task
- [ ] Not done this task
- [ ] Or this task




#

#

#

This wiki serves a dual purpose. To be a resource to players wanting more information about the game, and to be a record of the design, gameplay, and balancing decisions I have made, along with their rationale, during building Chunk Wars.


Table of Contents goes here in a helpful order

[Frequently Asked Questions](https://github.com/AllYourBlocks/ChunkWars/wiki/FAQ)

[Chunks](https://github.com/AllYourBlocks/ChunkWars/wiki/Chunks)


[Lobby](https://github.com/AllYourBlocks/ChunkWars/wiki/Lobby)

[Museum](https://github.com/AllYourBlocks/ChunkWars/wiki/Museum)

[Puzzle](https://github.com/AllYourBlocks/ChunkWars/wiki/Puzzle)




Chests

For the purposes of Chunk Wars gameplay, we only care about whether a chest we pre-populate with resources could be generated in a vanilla Minecraft world, we don't care about the relative weightings in loot tables. 

The relevant question is "is it possible?" and not "is it likely?"





<html>
<body>
<!--StartFragment--><h3 id="linking-to-heading-ids" style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0.5rem; font-weight: 500; line-height: 1.2; font-size: 1.75rem; padding-top: 20px; color: rgb(33, 37, 41); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Linking to Heading IDs<a class="anchorjs-link " aria-label="Anchor" data-anchorjs-icon="" href="https://www.markdownguide.org/extended-syntax/#linking-to-heading-ids" style="box-sizing: border-box; color: rgb(0, 123, 255); text-decoration: none; background-color: transparent; opacity: 0; -webkit-font-smoothing: antialiased; font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; color: rgb(33, 37, 41); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">You can link to headings with custom IDs in the file by creating a<span> </span><a href="https://www.markdownguide.org/basic-syntax/#links" style="box-sizing: border-box; color: rgb(0, 123, 255); text-decoration: none; background-color: transparent;">standard link</a><span> </span>with a number sign (<code class="language-plaintext highlighter-rouge" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14px; color: rgb(33, 37, 41); overflow-wrap: break-word;">#</code>) followed by the custom heading ID. These are commonly referred to as<span> </span><em style="box-sizing: border-box;">anchor links</em>.</p>

Markdown | HTML | Rendered Output
-- | -- | --
[Heading IDs](#heading-ids) | <a href="#heading-ids">Heading IDs</a> | Heading IDs

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; color: rgb(33, 37, 41); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, &quot;Liberation Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Other websites can link to the heading by adding the custom heading ID to the full URL of the webpage (e.g,<span> </span><code class="language-plaintext highlighter-rouge" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14px; color: rgb(33, 37, 41); overflow-wrap: break-word;">[Heading IDs](https://www.markdownguide.org/extended-syntax#heading-ids)</code>).</p><!--EndFragment-->
</body>
</html>
Linking to Heading IDs
You can link to headings with custom IDs in the file by creating a [standard link](https://www.markdownguide.org/basic-syntax/#links) with a number sign (#) followed by the custom heading ID. These are commonly referred to as anchor links.

Markdown	HTML	Rendered Output
[Heading IDs](#heading-ids)	<a href="#heading-ids">Heading IDs</a>	[Heading IDs](https://www.markdownguide.org/extended-syntax/#heading-ids)
Other websites can link to the heading by adding the custom heading ID to the full URL of the webpage (e.g, [Heading IDs](https://www.markdownguide.org/extended-syntax#heading-ids)).