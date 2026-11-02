<!-- Made from frontend/src/help/en.ts by frontend/scripts/help-wiki.ts – edit the help centre, not this page. -->

*The cabin's Home Assistant without opening a port: as an add-on or a container.*

> For the family's admin.

The gateway runs next to the other home's Home Assistant and calls your Smooth Family server over HTTPS, keeping the line open. No port is opened there, and it works behind 4G routers. The Home Assistant token stays in that home; the server can only ask for states and calls in the allowed domains – locks and alarms only if you add them.

## 1. Make a pairing code

Family settings → Sharing and connections → Smart home → Add a home through the add-on. Give it a name and choose the property; the eight-character code is valid for 24 hours.

![A home through the gateway, with its version.](images/gateway.webp)
*A home through the gateway, with its version.*

## 2. Install it – which way depends on Home Assistant

Settings → About in Home Assistant shows the installation type.

<details>
<summary>Home Assistant OS or Supervised: as an add-on</summary>

1. Settings → Add-ons → Add-on store → ⋮ → Repositories, and add https://github.com/burnwalled/smoothfamily.
2. Smooth Family shows in the store: install it.
3. Enter the server's address and the pairing code in its options, and start it.

The add-on uses Home Assistant's own token – no long-lived token is needed.

</details>

<details>
<summary>Home Assistant Container or Core: as a container of its own</summary>

Add-ons don't exist in these installations, so the gateway runs as a Docker container next to Home Assistant, or on a Raspberry Pi in that home. It needs a long-lived token from your Home Assistant profile.

1. Get the gateway folder from https://github.com/burnwalled/smoothfamily and build its image: docker build -t smooth-family-gateway gateway/
2. Start it with SF_SERVER (the server's address), SF_PAIRING_CODE, HA_URL and HA_TOKEN, and a volume for /data.
3. Its log says Paired as … and then Connected to ….

</details>

## 3. Updates

The gateway updates itself from your server – on by default. It only runs versions signed on the computer the releases are made on; even someone who took over the server couldn't run anything in the cabin. If a new version doesn't connect, the previous one comes back by itself. The home shows Latest version when it's up to date.

**Good to know**

- Replacing the gateway's computer, or a key that may have leaked? Make a new code – the old key stops working at once.
- If the line is down, a command fails at once instead of running late.

---

**See also:** [Connecting Home Assistant](Connecting-Home-Assistant) · [Updates](Updates)
