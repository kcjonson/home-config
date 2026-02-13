# Home Assistant Configuration

Backup and reference copy of my Home Assistant configuration files. These are added to Home Assistant manually.

## Structure

```
custom_components/    # Custom HA integrations (complex, stateful systems)
  gentle_wake/        # Sunrise alarm clock integration
packages/             # HA packages (self-contained YAML configs)
  hydro_tower.yaml    # Hydroponic tower pump & light automation
dashboards/           # Lovelace dashboard configs
  hydro_tower.yaml    # Hydro tower monitoring dashboard
docs/                 # Reference docs and guides
```

## Deployment

**Packages:** Copy to your HA `config/packages/` directory. Requires `homeassistant: packages: !include_dir_named packages` in `configuration.yaml`.

**Dashboards:** Paste view config into HA dashboard raw editor.

**Custom components:** Copy to your HA `config/custom_components/` directory.
