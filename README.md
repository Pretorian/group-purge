## group-purge
use this script to delete your group members programmatically 

# Overview

The FB Group Pruner is a JavaScript utility intended for execution within the browser's developer console. It automates the tedious manual process of clicking through multiple menus and confirmation modals to clean up a group's membership list.

Key Features

FIFO Execution: Processes members from top to bottom as they appear in the visible list.

Serialized Workflow: Handles the entire lifecycle of a removal (Open Menu → Select Remove → Confirm) before moving to the next member to prevent script collisions.

Precision Targeting: Specifically engineered to find the aria-label="Confirm" button within Facebook's complex, obfuscated React-based DOM.

Safety Throttling: Includes built-in sleep intervals (4 seconds) to mimic human interaction and reduce the risk of account flagging or rate-limiting.

Live Dashboard: Outputs real-time stats including current scan index, total removed count, and success percentages directly to the console.
