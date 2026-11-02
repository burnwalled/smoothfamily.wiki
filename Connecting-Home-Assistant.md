<!-- Made from frontend/src/help/en.ts by frontend/scripts/help-wiki.ts – edit the help centre, not this page. -->

*The home's Home Assistant directly – and other homes through the gateway.*

> For the family's admin.

Home Assistant in the same home as the Smooth Family server is connected directly, with its address and a long-lived token. Another home – the cabin – is connected through the gateway instead, without opening any port there.

1. In Home Assistant: your profile → Security → Long-lived access tokens → Create token. Copy it.
2. In Smooth Family: Family settings → Sharing and connections → Smart home.
3. Enter the address, e.g. http://homeassistant.local:8123, and the token, and tap Connect.
4. Add the devices that should show, and link the home to the right property.

![Homes and devices under Family settings.](images/homeassistant.webp)
*Homes and devices under Family settings.*

The token is kept encrypted on the server. Smooth Family reads states and switches what you have added; meters and sensors for energy and the odometer are only read.

**Good to know**

- Use an address that works from the server – an IP address is safest.
- Hosted families (on someone else's server) always connect through the gateway.

---

**See also:** [The gateway – Home Assistant in another home](The-gateway-Home-Assistant-in-another-home) · [The smart home](The-smart-home) · [Shopping lists in Home Assistant](Shopping-lists-in-Home-Assistant)
