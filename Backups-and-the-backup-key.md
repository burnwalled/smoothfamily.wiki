<!-- Made from frontend/src/help/en.ts by frontend/scripts/help-wiki.ts – edit the help centre, not this page. -->

*Nightly backups, sealed with a key only you keep.*

> For the server admin.

The server makes a backup every night and keeps 30 days. With a backup key they are sealed: the server can make them but never read them, and the key alone is enough to bring everything back on a new server.

![Backups, sealed with the key.](images/serverbackups.webp)
*Backups, sealed with the key.*

1. Server settings → Data → Make a backup key. The key is made in your browser; the server only gets its public half.
2. Save it in a password manager, print it or download it – and confirm with the last letters.
3. Check the key against the newest backup with Check my key.

> Without the key the backups can't be restored, and nobody can make it again for you.

---

**See also:** [Server settings](Server-settings) · [The family's data and backups](The-family-s-data-and-backups)
