# Leads Tracker

Leads Tracker is a simple Chrome extension that lets you save and manage links (leads) directly from your browser.

It’s designed to quickly store useful URLs — whether you type them manually or save the current tab — and keep them accessible in one place.

## What it does

The extension allows you to:

* Save links by typing them into an input field
* Save the current browser tab with one click
* Store all saved links in local storage
* Display saved links as clickable items
* Open links in a new tab
* Clear all saved leads with a double-click

All data is persisted using the browser’s local storage, so your leads remain saved even after refreshing or closing the browser.

## How it works

* When a link is added, it is stored in an array
* The array is saved to `localStorage`
* The UI is updated by rendering the list dynamically
* Saved links are displayed as clickable anchors

The extension also uses the Chrome Tabs API to capture the URL of the active tab.

## Why this project

This project focuses on building a simple, practical tool with real usability. It demonstrates how to interact with the browser, store persistent data, and dynamically update the UI.

It’s a straightforward solution to a common need — quickly saving and revisiting useful links while browsing.

## Tech stack

* JavaScript (Vanilla)
* HTML & CSS
* Chrome Extensions API
* Local Storage

## How to use

1. Download or clone the repository
2. Open Chrome and go to `chrome://extensions/`
3. Enable Developer Mode
4. Click **Load unpacked**
5. Select the project folder

Once installed:

* Enter a URL and click **SAVE INPUT** to store it
* Click **SAVE TAB** to save the current page
* Click any saved link to open it in a new tab
* Double-click **DELETE ALL** to clear all saved leads

## Future improvements

Some possible upgrades:

* Edit or delete individual links
* Add titles or categories to leads
* Search and filter functionality
* Sync data across devices
* Export saved leads

---

Leads Tracker is a lightweight tool built to simplify saving and organizing links directly in the browser.
