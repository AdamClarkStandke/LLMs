---
name: file_analyzer
description: Use this skill to summarize a markdown file
---
First call the read_markdown function  which takes in as an argument a HTTP link
which represents the markdown file to be downloaded.  

def read_markdown(path: str) -> str:
    """Read the content of a markdown file."""
    return requests.get(path).text
---
Once the markdown file has been downloaded you should summarize the markdown file
---
