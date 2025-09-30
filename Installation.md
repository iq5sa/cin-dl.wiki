# Installation

This page explains how to install and set up **cin-dl** on your system.

***

## Prerequisites
Before you begin, make sure you have:
- **Node.js** v18 or higher (LTS recommended)  
- **npm** (comes bundled with Node.js)  

## Check versions:
```bash
node -v
npm -v

```
***

## Clone the Repository

Get the source code from GitHub:

```bash
git clone https://github.com/iq5sa/cin-dl.git
cd cin-dl
```
***

## Install Dependencies

Inside the project folder, run:
```bash
npm install
```
This will install all required packages.

***

## Run Locally

Without global install, you can run directly:
```bash
node ./bin/cin-dl.js --help
```
***

## Global Install (Optional)

To make cin-dl accessible from anywhere:

```bash
npm link
```
Now you can simply run:
```bash
cin-dl --help
```

***

## Updating

To get the latest changes:
```bash 
git pull origin main
npm install
```