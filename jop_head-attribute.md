# jop_head

Attribute valid only for a script tag, when is true will be replaced with all script and css that compose the Jop libraries.

**example:**<br>
* `<script jop_head="true"/>`<br>
will be replaced with:<br>
`<link type="text/css" rel="stylesheet" href="/jop/jopscript/...">`<br>
`<script type="text/javascript" src="/jop/jopscript/..."></script>`<br>
`<script type="text/javascript" src="/jop/jopscript/..."></script>`
