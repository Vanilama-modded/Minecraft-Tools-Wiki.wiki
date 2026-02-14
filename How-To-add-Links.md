# Notice

This is meant for if you want to use this wiki as foundation for your own

# Minecraft Tools Wiki – Extender's Guide

## 1. How to add a new tool

### Method 1: Edit the tools.json file (Recommended)
Simply edit the `tools.json` file and add your new tool in the following format:

```json
{
    "tool": "Your Tool Category",
    "description": "Description of what the tool does",
    "links": [
        { "url": "https://example.com/tool1", "name": "Tool Name 1", "tooltip":"your tooltip"},
        { "url": "https://example.com/tool2", "name": "Tool Name 2", "tooltip":"your tooltip"}
    ],
    "price": "Free/Freemium/Paid"
}

