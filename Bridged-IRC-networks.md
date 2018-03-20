Split from [the network wishlist issue](https://github.com/matrix-org/matrix-appservice-irc/issues/208).

## Hosted on matrix.org

<table>
    <tr>
        <th>Network Name</th>
        <th>Room alias format</th>
        <th>Appservice user</th>
        <th>Room for Support</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>EsperNet</td>
        <td>#_espernet_#channame:matrix.org</td>
        <td>@espernet-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>Foonetic</td>
        <td>#_foonetic_#channame:matrix.org</td>
        <td>@foonetic-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>freenode<a href="#user-content-foot1"><sup>[1]</sup></a></td>
        <td>#freenode_#channame:matrix.org</td>
        <td>@appservice-irc:matrix.org<a href="#user-content-foot2"><sup>[2]</sup></a></td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>GIMPNet<a href="#user-content-foot3"><sup>[3]</sup></a</td>
        <td>#_gimpnet_#channame:matrix.org</td>
        <td>@gimpnet-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>Moznet</td>
        <td>#mozilla_#channame:matrix.org</td>
        <td>@mozilla-irc:matrix.org<a href="#user-content-foot1"><sup>[1]</sup></a></td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>OFTC</td>
        <td>#_oftc_#channame:matrix.org</td>
        <td>@oftc-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>Rizon</td>
        <td>#_rizon_#channame:matrix.org</td>
        <td>@rizon-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
    <tr>
        <td>Snoonet</td>
        <td>#_snoonet_#channame:matrix.org</td>
        <td>@snoonet-irc:matrix.org</td>
        <td>#irc:matrix.org</td>
        <td></td>
    </tr>
</table>

## Hosted by network itself

<table>
    <tr>
        <th>Network Name</th>
        <th>Room alias format</th>
        <th>Appservice user</th>
        <th>Room for Support</th>
        <th>Comment?</th>
    </tr>
    <tr>
        <td>darkfasel (experimental)</td>
        <td>#channame:darkfasel.net</td>
        <td>@IRC-Darkfasel:darkfasel.net</td>
        <td>None</td>
        <td></td>
    </tr>
    <tr>
        <td>hackint</td>
        <td>#channame:irc.hackint.org</td>
        <td>@appservice-irc:irc.hackint.org</td>
        <td>#matrix:irc.hackint.org</td>
        <td></td>
    </tr>
    <tr>
        <td>IRCnet</td>
        <td>#_ircnet_#channame:irc.snt.utwente.nl</td>
        <td>@ircnet:irc.snt.utwente.nl</td>
        <td>#_ircnet_#matrix-irc:irc.snt.utwente.nl</td>
        <td>Hosted by SNT</td>
    </tr>
    <tr>
        <td>random.sh</td>
        <td>#channame:random.sh</td>
        <td>@irc_bot:random.sh</td>
        <td>#random:random.sh</td>
        <td></td>
    </tr>
</table>

## Hosted by third party

*These bridges naturally have an permission to exist or they wouldn't work for having too many connections which require an I:line to fix.*

<table>
    <tr>
        <th>Network Name</th>
        <th>Room alias format</th>
        <th>Appservice user</th>
        <th>Room for Support</th>
        <th>Comment?</th>
    </tr>
    <tr>
        <td>fc00</td>
        <td>#fc00-irc_#channame:m.trnsz.com</td>
        <td>@fc00ircmtx:m.trnsz.com</td>
        <td>None</td>
        <td></td>
    </tr>
    <tr>
        <td>PirateIRC</td>
        <td>#pirateirc_#channame:diasp.in</td>
        <td>@pirateirc:diasp.in</td>
        <td>#diasp.in:diasp.in</td>
        <td>Ran by Indian Pirates</td>
    </tr>
</table>

## Footnotes
1. <a name="foot1"></a>Freenode and Moznet don't have the leading `_` as they are older than the practice of putting the underscore to the beginning.
2. <a name="foot2"></a>All IRC networks used to be under this appservice user.
3. <a name="foot3"></a>This includes both irc.gimp.org and irc.gnome.org, as they are the same thing.
