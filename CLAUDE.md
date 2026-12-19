# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

The repository is empty: no code, build system, tests or tooling have been chosen yet. Update this file with build, lint and test commands (including how to run a single test) and an architecture overview once the first code lands.

## Project context

- This is the software ecosystem for an e-commerce brand that sells on **Shopee Indonesia**. All amounts are in **IDR** (Indonesian Rupiah, no minor units in practice).
- First component: a **finance books tool**. The owner exports reports from Shopee Seller Centre and uploads them to the tool, which generates the bookkeeping records (the "books") automatically.
- Shopee exports are uploaded in **monthly increments**, and the owner intends to export all available Shopee reports, so the ingestion layer should expect several report types per month and re-uploads of the same period.
