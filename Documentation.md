Never hesitate to take a look at the code in case of confusion ! 😉

---

* [Page](#Page)
* [Link](#Link)
  * [ReactLink](#ReactLink)
  * [MsgLink](#MsgLink)
  * [RootLink](#RootLink)
* [Help](#Help)

---

### `Page`

Class representing a page of the help system. A page is displayed to the user, and the user can navigate through pages using reactions or messages.

**Attributes :**

|Name|Type|Description|
|:--:|:--:|---------|
|`msg`|`str`| Message to send to the user when displaying the page. |
|`links`|`list` of `Link`| List of links associated to this page. These are the possible path to navigate to another page. |
|`msg_link`|`MsgLink`| `MsgLink` if there is one. It's not part of the link list because there can't be several MsgLink associated to a given page. |
|`parent`|`Link`| Link to the parent page. |
|`root`|`Link`| Link to the root page. |
|`sep`|`str`| String used to separate the message and the links description. Used only for formatting messages to send to user. |
|`links_sep`|`str`| String used to separate each link description. Used only for formatting messages to send to user. |

---

**Methods :**

&nbsp;

```python
__init__(msg='', sep='\n\n', links_sep='\n')
```

Constructor. All links are set to `None` or empty list.

|Argument|Type|Default|Description|
|:------:|:--:|:-----:|-----------|
|`msg`|`str`|`''`| Message to send to user when displaying this page. |
|`sep`|`str`|`'\n\n'`| String used to separate the message and the links description while formatting the message to send. |
|`links_sep`|`str`|`'\n'`| String used to separate each links description while formatting the message to send. |

&nbsp;

&nbsp;

```python
link(pages, reaction=None, description=None, callbacks=[], user_input=False, is_parent=True, parent_reaction='🔙')
```

Create a link between the current page and the given page(s). 
This method is used to construct the tree. 

|Argument|Type|Default|Description|
|:------:|:--:|:-----:|-----------|
|`pages`|`list` of `Page` or `Page`|  | Pages to associate to this link. |
|`sep`|`str`|`'\n\n'`| String used to separate the message and the links description while formatting the message to send. |
|`links_sep`|`str`|`'\n'`| String used to separate each links description while formatting the message to send. |