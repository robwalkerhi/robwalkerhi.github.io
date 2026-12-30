<script lang="ts">
    import Month from './Month.svelte'

	let {selectedRingId} = $props();
</script>

<div class="flex flex-col space-y-3 mt-8">
{#if selectedRingId === 1}
    <Month month="April">
        Turn 1 years old.
    </Month>
{/if}
{#if selectedRingId === 2}
    <Month month="April">
        Turn 2 years old, likely start babbling a couple words.
    </Month>
{/if}
{#if selectedRingId === 3}
    <Month month="April">
        Turn 3 years old, start anunciating.
    </Month>
{/if}
{#if selectedRingId === 4}
    <Month month="April">
        Turn 4 years old.
    </Month>
{/if}
{#if selectedRingId === 5}
    <Month month="April">
        Turn 5 years old.
    </Month>
{/if}
{#if selectedRingId === 6}
    <Month month="April">
        Turn 6 years old.
    </Month>
    <Month month="September">
        Start Grade 1 at the York School.
    </Month>
{/if}
{#if selectedRingId === 7}
    <Month month="April">
        Turn 7 years old.
    </Month>
    <Month month="September">
        Start Grade 2 at the York School.
    </Month>
{/if}
{#if selectedRingId === 8}
    <Month month="April">
        Turn 8 years old.
    </Month>
    <Month month="September">
        Start Grade 3 at the York School.
    </Month>
{/if}
{#if selectedRingId === 9}
    <Month month="April">
        Turn 9 years old.
    </Month>
    <Month month="September">
        Start Grade 4 at the York School.
    </Month>
{/if}
{#if selectedRingId === 10}
    <Month month="April">
        Turn 10 years old.
    </Month>
    <Month month="September">
        Start Grade 5 at UCC.
    </Month>
{/if}
{#if selectedRingId === 11}
    <Month month="April">
        Turn 11 years old.
    </Month>
    <Month month="September">
        Start Grade 6 at UCC.
    </Month>
{/if}
{#if selectedRingId === 12}
    <Month month="January">
        Concussion from skiing.
    </Month>
    <Month month="April">
        Turn 12 years old.
    </Month>
    <Month month="September">
        Start Grade 7 at UCC.
    </Month>
{/if}
{#if selectedRingId === 13}
    <Month month="April">
        Turn 13 years old.
    </Month>
    <Month month="September">
        Start Grade 8 at UCC.
    </Month>
{/if}
{#if selectedRingId === 14}
    <Month month="April">
        Turn 14 years old.
    </Month>
    <Month month="September">
        Start Grade 9 at UCC.
    </Month>
    <Month month="November">
        Join the crew team.
    </Month>
{/if}
{#if selectedRingId === 15}
    <Month month="April">
        Turn 15 years old.
    </Month>
    <Month month="September">
        Start Grade 10 at UCC.
    </Month>
{/if}
{#if selectedRingId === 16}
    <Month month="April">
        Turn 16 years old.
    </Month>
    <Month month="September">
        Start Grade 11 at UCC.
    </Month>
{/if}
{#if selectedRingId === 17}
    <Month month="April">
        Turn 17 years old.
    </Month>
    <Month month="September">
        Start Grade 12 at UCC.
    </Month>
{/if}
{#if selectedRingId === 18}
    <Month month="April">
        Turn 18 years old.
    </Month>
    <Month month="May">
        Decide to take a Gap Year before college.
    </Month>
    <Month month="September">
        Start working at startup.
    </Month>
{/if}
{#if selectedRingId === 19}
    <Month month="April">
        Turn 19 years old.
    </Month>
    <Month month="February">
        Stop working at startup, start travelling in Southeast Asia.
    </Month>
    <Month month="May">
        Stop travelling in Southeast Asia, take Canadian Securities Course.
    </Month>
    <Month month="September">
        Start first year at Harvard.
    </Month>
{/if}
{#if selectedRingId === 20}
    <Month month="April">
        Turn 20 years old.
    </Month>
    <Month month="September">
        Start sophomore year at Harvard.
    </Month>
{/if}
{#if selectedRingId === 21}
    <Month month="March">
        COVID pandemic hits, move home during spring break.
    </Month>
    <Month month="April">
        Turn 21 years old.
    </Month>
    <Month month="May">
        Decide to take gap year during COVID.
    </Month>
    <Month month="September">
        Start working at Shopify.
    </Month>
{/if}
{#if selectedRingId === 22}
    <Month month="April">
        Turn 22 years old.
    </Month>
    <Month month="June">
        Stop working at Shopify.
    </Month>
    <Month month="July">
        Travel to Michigan and Boston and Montana.
    </Month>
    <Month month="August">
        Lead digital FOP.
    </Month>
    <Month month="September">
        Start junior year at Harvard.
    </Month>
{/if}
{#if selectedRingId === 23}
    <Month month="April">
        Turn 23 years old.
    </Month>
    <Month month="September">
        Start senior year at Harvard.
    </Month>
{/if}
{#if selectedRingId === 24}
    <Month month="April">
        Turn 24 years old.
    </Month>
    <Month month="May">
        Graduate from Harvard.
    </Month>
    <Month month="June">
        Hike the Sawtooths, hike the Skyline Trail, hike the Rockwall Trail.
    </Month>
    <Month month="June">
        Visit Prague and Munich, hike the TMB, visit Berlin.
    </Month>
    <Month month="August">
        Hike an ECT section (solo), hike the Collegiate Peaks West, canoe trip in Boundary Waters, support FOP base camp.
    </Month>
    <Month month="September">
        Move to SF, romantic weekend.
    </Month>
    <Month month="October">
        Start working at Meta.
    </Month>
{/if}
{#if selectedRingId === 25}
    <Month month="January">
        Tahoe skip trip, start growing Indigo and Lavendar and Tobacco from seed.
    </Month>
    <Month month="February">
        Lake Louise ski trip.
    </Month>
    <Month month="March">
        Trail run in Santa Cruz Mountains, brunch at Alice's, play tennis,
        visit the DeYoung for the first time.
    </Month>
    <Month month="April">
        Turn 25 years old, party bus friend's birthday party, Taco Bell Cantina for the first time.
    </Month>
    <Month month="May">
        Swan Lake at SF symphony, Stanford Law Prom, trail run before work, 
        Big Sur camping trip, Saya Gray at Rickshaw Stop.
    </Month>
    <Month month="June">
        Fred Again at Stanford Frost Ampitheater (and simultaneously learn who Fred Again is), 
        Alexander Stewart at Cafe du Nord, Stanford Law graduatation.
    </Month>
    <Month month="July">
        Yosemite weekend trip, beautiful sunrise, Tahoe summer trip.
    </Month>
    <Month month="August">
        Thru-hike the JMT, visit Toronto.
    </Month>
    <Month month="September">
        Diplo's run club, Hozier at Shoreline, SEB at Rickshaw Stop.
    </Month>
    <Month month="October">
        Seattle work trip, Langdon Hall birthday trip, Tahoe fall trip.
    </Month>
    <Month month="November">
        Sequoia NP during Thanksgiving, ceramics at Stanford, RKS at Bill Graham, sprint at work.
    </Month>
    <Month month="December">
        Stop sprinting at work, fly back to Toronto.
    </Month>
{/if}
{#if selectedRingId === 26}
    <Month month="January">
        Decide to move apartments, try private pilates lessons, first Mycological Society of SF meeting.
    </Month>
    <Month month="February">
        Start new physio, see complete works of Revel at the SF symphony, 
        hike 16mi along Dipsea Trail, attend a film festival, 
        apartment hunt, 
        Sheng Wang at Palace of Fine Arts, 
        travel to New Zealand, try canyoneering, 
        run 8 miles to mail a letter from NZ to SF, hire movers.
    </Month>
    <Month month="March">
        Get promoted to IC4 at work, move apartments, see Maude Latour at the Independent, 
        see Flipturn at Fox, do a Barry's Bootcamp, 
        see a Killing My Lobster comedy sketch on my own,  
        do watercolors on the top of Mt. Tam.
    </Month>
    <Month month="April">
        Drag show at Oasis, experience heartbreak and spin out, 
        run a half marathon through GGP, fall ill w a bad cold, 
        go out for dinners, reconnect w friends, 
        attend SF MoMA Art Bash after-party, celebrate a birthday in Dolores, 
        camp on Angel Island, turn 26 years old.
    </Month>
    <Month month="May">
        See the Berkeley Botanical Gardens, finish making homemade cigars, 
        host a Tobacco Party w said cigars, 
        host a bday party for myself for the first time, start improv lessons at Endgames, 
        see Overmono at 1015 Folsom, 
        run Bay to Breakers, take a ferry to vallejo and have BBQ.
    </Month>
    <Month month="June">
        Stern Grove, hotpot, bar trivia, 
        Ocean Beach bonfire, game night, 
        weekend Yosemite trip (Clouds Rest), 
        perform improv, skydiving, SF pride, 
        Lake Street Dive at Frost Ampitheater.
    </Month>
    <Month month="July">
        Wine bar, bar trivia, retreat in marin, host a DnD one-shot campaign, 
        travel to Lake Louise for Mom/Dad's 65th and 70th bdays, 
        hike and picnic on Mt. Tam, first time at banya, 
        knitting circle.
    </Month>
    <Month month="August">
        Brother's bachelor party in NYC, scavenger hunt, 
        book club, OSL (Tyler, Doechii, Hozier, Wallows, and more), 
        make skits, perform improv, day trip, Japanese Breakfast.
    </Month>
    <Month month="September">
        Brother's wedding, transition teams at work, 
        visit NYC, host a fanfiction competition, 
        design and professionally print said fanfiction, 
        weekend trip in Desolation Wilderness, 
        film festival.
    </Month>
    <Month month="October">
        Fall ill, spa day (eyebrows threaded, pedicures, banya), 
        work v hard, see community theater, see Wagner's Parsifal, 
        meet two famous SF muralists, perform improv on Halloween, 
        dance at Mission Danceoween.
    </Month>
    <Month month="November">
        Work hard, see Small Pools at the Independent, 
        camp in Point Reyes, 
        make sake, 
        visit Toronto for American Thanksgiving.
    </Month>
    <Month month="December">
        Book club, sell clothes at a party, cave rave in sutro baths, 
        lightscape in GGP, 
        Lake Merced holiday relay (4.5mi in 7min/mi), 
        presidio polar plunge, murder mystery party in Oakland, 
        visit Calgary, downhill/nordic ski in Lake Louise.
    </Month>
{/if}
{#if selectedRingId === 27}
    <Month month="January">
        Celebrate NYE in Toronto, take my first oncall shift on the new team, eat Nepalese food, dine in Palo Alto, eat lamb, 
        design & print a book cover, host the second Aria Symposium fanfic competition, watch sketch comedy solo, go to Sketchfest, 
        craft at crafternoon, perform improv, learn at PowerPoint night, eat fish & chips at Soused, 
        get rocked surfing at Stinson Beach.
    </Month>
    <Month month="February">
        Attend an après-ski birthday, watch a silly film festival, see Del Water Gap at Masonic, work hard.
    </Month>
    <Month month="March">
        Perform improv & graduate from 401, work hard, backpack in Big Sur, cowboy camp under the stars, watch a meteor shower, 
        swim in hot springs, see a Horse Girl art exhibition, three-legged race in a GGP Olympics, play volleyball, dance at a GGP DJ set, 
        craft in Alamo crafternoon, run 10mi in Point Reyes, eat buffalo milk ice cream, learn how to shuck oysters.
    </Month>
    <Month month="April">
        Turn 27 years old, throw an oyster-themed birthday park hang,
        do Haum yoga, let go of a friendship, make a friend, make even more friends at an Alabama Hills desert trip, 
        take silly photos, play connect four, watch my brother's NYC play, run past cherry blossoms, 
        get $49 omakase, party in the SF library, sing karaoke, try Blood on the Clocktower.
    </Month>
    <Month month="May">
        Backpack in Utah, see Capitol Reef NP, eat raw Kodiak pancakes, touch petrified wood, 
        faint in Salt Lake City, survive 5/20 layoffs, travel to Indonesia with family, 
        ride a horse, get too close to Komodo dragons, carve masks, hike, efoil, get spoiled in first class, do therapy.
    </Month>
    <Month month="June">
        Travel to NYC for work, crash a dance party in the NYC French embassy, buy a squeeze cheese, 
        feel stressed, eat Katz's deli, hike the Lost Coast Trail, almost get locked out of a car, 
        graduate from improv 501, learn at a photorealism house show, 
        trail run, do the twist, host movie nights.
    </Month>
    <Month month="July">
        Hike in Marin for a friend's birthday, buy Tartine pastries, celebrate an improv park birthday, warm a house,
        try & fail to organize improv for friends, watch the World Cup, dance at Northern Nights music festival, 
        camp under redwoods, get rocked to sleep by heavy dubstep, celebrate birthdays in GGP and at Mothership, visit Toronto, sing happy birthday to my nephew, 
        break the bank framing custom art, listen to Todd Terje at 1015 Folsom, eat McDonald's to collect World Cup cups, get promoted to IC5.
    </Month>
    <Month month="August">
        Host a Bean Party, fall sick, eat at a dinner party, find a new roommate, 
        revamp the kitchen, install under/over-cab lighting, 
        eat at the Progress with work friends, start woodworking, celebrate a Canada-themed going away party, sweep in Kahoot, lose in Cranium, 
        host my roommate's birthday party, say goodbye to the Broadway house.
    </Month>
    <Month month="September">
        Repeat improv 501, woodwork a dovetail bench & walnut cabinet, travel to Tennessee to support a friend running the Baby Barkley, 
        meet Lazarus Lake, coin the nickname 'little kitty', see tiny doors in Atlanta, cook for Soused dinner series, watch a silly film festival, 
        go to Portola, see Soulwax, dance in Despacio, cook a flourless chocolate cake for a second date, play Chopin at a talent show.
    </Month>
    <Month month="October">
        Organize a paint night for my dining room wall, welcome a friend to SF from Seattle at Casements, perform improv, host my parents in SF, 
        host family & friends for Canadian Thanksgiving, make a tourtière, play Chopin at a 2nd talent show, 
        make a eucalyptus crown, dance at a Surrealist Ball, host a Halloween party, try at Halloween for the first time, 
        make a beautiful cardboard shrimp, hand out Costco shrimp at Mission Danceoween.
    </Month>
    <Month month="November">
        Work hard, try a HIIT class, chase a chicken, attend the inaugural Pickle Ball, go to a clothing sale, 
        make crepes, reminisce at a prom-themed party, prompose, fulfill my very late 2025 New Year's resolution, 
        see Slow Pulp and Snuggle at Fillmore, pet a miniature horse, get featured on NPR's Instagram, listen to Superfan, find I like both pancakes & waffles, celebrate four Friendsgivings.
    </Month>
    <Month month="December">
        Eat turkey from Utah, make pirozhki, spa at Alchemy Springs, eat edible candles, 
        attend a German Advent party, host an Italian Alps Christmas party, say goodbye to a friend at Zeitgeist,
        transport 10ft planks of black walnut from Berkeley to SF on public transit, perform at Holidaze improv, 
        travel to Toronto for Christmas, make Peking duck.
    </Month>
{/if}
</div>