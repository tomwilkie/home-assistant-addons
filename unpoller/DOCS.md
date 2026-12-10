# Unofficial Home Assistant Add-ons: Unpoller

Rclone bundled as an Home Assistant add-on.

## How to use

After installation you will need to provide either a configuration file or set
Environment Variables.

For options and format see <https://unpoller.com/>

## Config file

The add-on reads its config file from its own config folder, which Home
Assistant mounts at `/config` inside the add-on. On the host this is
`/addon_configs/<id>_unpoller/`, where `<id>` is the repository prefix shown in
the add-on's slug. Put your `up.conf` there; the default
`dynamic_configuration_path` is `/config/up.conf`.

If there is no file at that path, the add-on runs on environment variables
(`env_vars`) alone.

### Moving from an earlier version

Versions before 5.12.0_2 read `/config/addons/unpoller/up.conf` from Home
Assistant's config folder, which the add-on can no longer see. If you use a
config file:

1. Move `up.conf` from `/config/addons/unpoller/` to
   `/addon_configs/<id>_unpoller/`.
1. Set `dynamic_configuration_path` to `/config/up.conf`.

If you leave the option at the old default, the add-on uses `/config/up.conf`
and logs a warning.

## UniFi credentials

Set the add-on's credential options instead of putting the credentials in
`env_vars`. The Home Assistant UI hides these options, and each one takes a
`!secret <name>` reference to Home Assistant's `secrets.yaml`, so the value
stays out of the add-on's configuration and its backups:

- `unifi_api_key`: an API key for the UniFi controller. We recommend an API key,
  because you can revoke it without changing an account password. When it is
  set, unpoller ignores the user and password.
- `unifi_password`: the password for the controller user. Set the user with
  `UP_UNIFI_DEFAULT_USER` in `env_vars`.

For example, add the key to `secrets.yaml`:

```yaml
unifi_api_key: YOUR_API_KEY
```

Then set the option to the reference:

```yaml
unifi_api_key: "!secret unifi_api_key"
```

Supervisor reads the secret when the add-on starts. If you change it in
`secrets.yaml`, restart the add-on.

If `env_vars` also sets `UP_UNIFI_DEFAULT_API_KEY` or `UP_UNIFI_DEFAULT_PASS`,
that value overrides the option and the add-on logs a warning. Remove it from
`env_vars`.
