<!-- Made from frontend/src/help/en.ts by frontend/scripts/help-wiki.ts – edit the help centre, not this page. -->

*Smooth Family and the server's parts, by themselves – and the gateways' versions.*

> For the server admin.

The database, Redis, the web server and the search engine get security fixes between Smooth Family's releases. Choose whether they go in by themselves in a weekly window or after your approval. A backup is made first, and if the new versions don't come up the old ones are put back.

![Versions, the window and the gateways.](images/serverupdates.webp)
*Versions, the window and the gateways.*

## Smooth Family itself

Choose a channel under Smooth Family itself, and the server updates the app too, at the same time as the rest: Stable follows the releases, Beta every change as soon as it is done. Only versions signed by the project are put in, the database is saved first, and if the new version doesn't start, the old one and its database come back. Off until you choose – looking is a call to GitHub.

The Gateways card shows every gateway on the server, the version each reported and whether it updates itself – so you see that all are up to date.

> The server's update.sh has to be scheduled hourly once (on a Synology: Task Scheduler, user root) for updates to be put in.

---

**See also:** [The gateway – Home Assistant in another home](The-gateway-Home-Assistant-in-another-home) · [Server settings](Server-settings)
