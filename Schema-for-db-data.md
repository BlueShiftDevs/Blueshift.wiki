### CARD
    schema {
      _id: number
      number: string
      //setId: string // don't know how we are organizing the product releases yet
      devTags: [string]
      versions : [{
        timestamp: dateTime // JS doesn't have a type for this, but i'll find a library
        userId: string // user that made this version
        name: string
        type: string (match(this, /[CELSU]/)) // C for CREW, E for EVENT, L for LOCATION, S for SHIP, U for UPGRADE
        traits: [string]
        cost: number (match(type, /[SCEU]/)) // might allow X costs later to allow new designs
        icons: string (match(type, /[CEU]/) && match(this, /[ACEM*]+/)) // A for ACTIVATE, C for CONSTRUCT, E for EXPLOIT, M for MANEUVER, * for WILDCARD
        ctrlCap: number (match(type, /L/))
        infCap: number (match(type, /L/))
        scan: string (match(type, /L/) && match(this, /[AMLS]/))
        maxCopies: (match(type, /[CEU]/))
        hull: number (match(type, /[SU]/)) // might accomodate more types later to allow new designs
        crewCap: number (match(type, /[S]/)) // might accomodate more types later to allow new designs
        crewSize: number (match(type, /[C]/)) // might accomodate more types later to allow new designs
        upgdCap: number (match(type, /[S]/)) // might accomodate more types later to allow new designs
        upgdSize: number (match(type, /[U]/)) // might accomodate more types later to allow new designs
        pstgCap: number (match(type, /[C]/)) // might accomodate more types later to allow new designs
        abilities: [string] // need to codify this schema later -- this will be a complicated process but will automate a lot of rules
        conditions: [string] (match(type, /[EU]/)) // might accomodate more types later to allow new designs }]
      notes: [{
        timestamp: dateTime
        userId: string //we'll need to do a join or separate query to grab this data from its collection
        message: string //this will be sanitized on the API end, and possibly the UI, eventually ability to use markdown and card links }]}`

Regex notes:  
/^[ACEM*]*$/ for action icons  
/^[CELSU]{1}$/ for card type on a card
/^[CELSU]+$/ for matching a card type    
/^[AMLS]{1}$/ for location types  