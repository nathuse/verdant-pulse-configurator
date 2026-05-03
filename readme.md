# Verdant Pulse — Wellness Journey Configurator

A multi-step interactive product configurator built as a Shopify custom page section.

## How It Works

The configurator collects two inputs from the customer:
1. **Health Goal** — metabolic / circadian / cognitive
2. **Experience Level** — beginner / intermediate / advanced

It then queries the Shopify AJAX Search API (`/search/suggest.json`) to find
products tagged with matching values and renders them as a "Protocol Bundle."

## Product Tag System

Every product in your Shopify store must be tagged correctly for the
configurator to find it. Use this exact format:

| Tag | Values | Example |
|-----|--------|---------|
| `goal:` | metabolic, circadian, cognitive | `goal:metabolic` |
| `level:` | beginner, intermediate, advanced | `level:beginner` |
| `type:` | supplement, service | `type:service` |

**A supplement product needs 3 tags:**
`goal:metabolic`, `level:beginner`, `type:supplement`

**A service product needs 2 tags:**
`goal:metabolic`, `type:service`

## File Structure