Let's see how to customize messages from the help system.

![](https://user-images.githubusercontent.com/22237185/58367919-26507980-7f20-11e9-9537-6a52f4db3a11.PNG)

&nbsp;

**1. The main message of the page.** You can change it through the [Page constructor](https://github.com/astariul/discord_interactive_help/wiki/Documentation#page-1).

```python
page_help = Page('Help pages are simply a tree of pages and the system naviguate through this tree.\n')
```

&nbsp;

**2. The description of each link.** You can change it when creating a link to a page with the [link method](https://github.com/astariul/discord_interactive_help/wiki/Documentation#link).

```python
page_help.link(page_react, description='What about reaction ?')
```

&nbsp;

**3. The emoji of reaction for a given link.** You can change it when creating a link to a page with the [link method](https://github.com/astariul/discord_interactive_help/wiki/Documentation#link). By default, the emoji used is the digit emoji.

```python
page_help.link(page_react, description='What about reaction ?')                     # Use default emoji
page_help.link(page_react, reaction='👌', description='What about reaction ?')      # Use customized emoji
```

&nbsp;

**4. The emoji for the parent page.** You can change it either when creating a link to a page with the [link method](https://github.com/astariul/discord_interactive_help/wiki/Documentation#link), or by setting a parent page separately with the [parent_of method](https://github.com/astariul/discord_interactive_help/wiki/Documentation#parent_of).

```python
page_help.link(page_react, description='What about reaction ?', parent_reaction='👌')        # Specified when 
# parent reaction is automatically created when making a link

page_guild.parent_of(page_guild_register, parent_reaction='👌')              # Specified when creating a new parent link
```

&nbsp;

**5. The emoji for the root page.** You can change it when setting a root page with the [root_of method](https://github.com/astariul/discord_interactive_help/wiki/Documentation#root_of).

```python
root.root_of([page_react, page_everyone, page_slow, page_help, page_cmd], root_reaction='👌')
```

&nbsp;

**6. The emoji for quitting.** You can change it with the [Help constructor](https://github.com/astariul/discord_interactive_help/wiki/Documentation#help-1).

```python
h = Help(client, root, quit_react='👌')
```