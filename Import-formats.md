## Description

Each import source in LayoutPreview supports three different URLs:
 * To fetch a specific article
 * To list available articles
 * Optionally to fetch articles for a specific user/author (typically the user currently logged in)

### Examples
 * Article URL: http://yourdomain.com/feed/articles?id={articleId}
 * List URL: http://yourdomain.com/feed/articles  
 * Author URL: http://yourdomain.com/feed/articles?author={username}

`{username}` will be replaced by the username of the user logged in.    
`{articleId}` will be replaced by the ID of the article being imported.

## List import format

Content from the list and author URLs must adhere to the structure below.  
Both `created` and `modified` follows the [RFC 2822 Date and Time Specification](http://tools.ietf.org/html/rfc2822#page-14)  
Example format for CST: "EEE, DD MMM YYYY HH:mm:ss +01:00"

```javascript
[
    {
        "contents": {
            "title": "The Company Inc about to launch new mobile app"
        },
        "meta": {
            "id": "10000001",
            "created": "Mon, 25 Feb 2013 23:59:14 +0100",
            "modified": "Wed, 27 Feb 2013 10:03:59 +0100"
        }
    },
    {
        "contents": {
            "title": "Chairman at Company Inc: - Mobile publication is the future!"
        },
        "meta": {
            "id": "10000002",
            "created": "Sun, 24 Feb 2013 21:05:50 +0100",
            "modified": "Wed, 27 Feb 2013 10:00:53 +0100"
        }
    }
    // etc
]
```

## Article import format

### The basic structure

```javascript
{
    // In the `contents` object you can send any data you'd like.
    // Everything here will be indexed and available through the DrMobile API
    // The only required field is `source` which contains the ALF-XML of the article
    "contents": {
        "source": "<article>....</article>",
        "title": "...",
        "excerpt": "...",
        "body": "..."
    },
    // This behaves just like `contents`. Send any data here to have it indexed and availble through the API
    // The only required field is `id`.
    "meta": {
        "id": "12738914789",
        "category": "..."
    }
}
```

## ALF HTML

This is an example of the article HTML that needs to be present in `contents.source`.
For the sake of this example, we've only included parts of this article.

```html
<article class="template-article-default section-reportasje" data-map="article">
    <figure class="alf-is-optional">
        <span data-map="section">Reportasje</span>
    </figure>
    <figure>
        <header data-map="title">
             <h1>- Det er altfor mye dop</h1>
        </header>
    </figure>
    <figure>
        <header data-map="excerpt">
            <p>TRONDHEIM (VG): Odd Berg (89) var en av landets beste syklister på 1950-tallet. Nå gidder han ikke se sykkel på TV lenger.</p>
        </header>
    </figure>
    <figure>
        <div data-map="byline">Av Øystein Lie</div>
    </figure>
    <figure>
        <div class="media-element" data-map="4x3-large">
            <img width="1024" height="768" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-1024x768/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-2048x1536/225064.jpg" />
            <div class="alf-is-removable overlay overlay-bottom overlay-caption">GRUSER REKORDEN. Odd Berg setter norsk rekord på en kilometer på bane i Trondheim i 1952. Tiden ble 1.18.8 – på grus! Foto: PRIVAT.</div>
        </div>
        <div class="media-element" data-map="4x3-large-media-only">
            <img width="1024" height="768" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-1024x768/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-2048x1536/225064.jpg" />
        </div>
        <div class="media-element" data-map="4x3-small">
            <img width="460" height="345" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-460x748/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-920x1496/225064.jpg" />
            <div class="alf-is-removable overlay overlay-bottom overlay-caption">GRUSER REKORDEN. Odd Berg setter norsk rekord på en kilometer på bane i Trondheim i 1952. Tiden ble 1.18.8 – på grus! Foto: PRIVAT.</div>
        </div>
        <div class="media-element" data-map="4x3-small-media-only">
            <img width="460" height="345" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-460x748/225064.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298161/1/box-920x1496/225064.jpg" />
        </div>
    </figure>
    <p>Hjemme i stuen på Ranheim utenfor Trondheim sitter en av landets beste syklister på 1950-tallet, Odd Berg (89), og rister oppgitt på hodet.</p>
    <p>– Det er avskyelig at sykkelsporten er blitt slik. Jeg har mistet lysten til å se på sykkelritt på TV. Det virker som de som sykler i dag ikke er glad i sporten, bare i penger, sier Berg.</p>
    <p>For det er sannelig ikke lett å være syklist om dagen. Amerikanske dopingmyndigheter har fratatt Lance Armstrong alle syv gullmedaljer i Tour de France, samt alle premier og pengepremier fra høsten 1998. Vi vil aldri få se Armstrong på et sykkelsete
        igjen.</p>
    <p>– Det vil jeg ikke spekulere i, svarer Berg kort.</p>
    <p><strong>RØDE OG GULE PILLER:</strong> Det kan likevel hende han fikk dop i seg ufrivillig under det årlige svenske seksdagers sykkelrittet som han deltok i flere ganger, men han tror ikke det.</p>
    <p>Berg syklet vanligvis på en norsk Diamant-sykkel, men fikk beskjed om å støtte en av de svenske sykkelfabrikantene Monark eller Crescent, hvis ikke kom han til å bli kastet i grøfta etter hundre meter. Etter mye om og men gikk han for Monark. Da ble
        han også innlemmet i Monarks team.</p>
    <p>– Alle som syklet for dem fikk utstyret de skulle ha, og før hvert ritt fikk rytterne hvert sitt pillesett. Røde piller skulle tas etter fem mil, gule etter ti mil, nye piller etter 15 mil – og så drikke cola like før spurten tok til, sier Berg.</p>
    <p><em>– Merket du at det var dop?</em>
    </p>
    <figure>
        <div class="media-element" data-map="3x4-large">
            <img width="576" height="768" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-1024x768/225065.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-2048x1536/225065.jpg" />
            <div class="alf-is-removable overlay overlay-bottom overlay-caption">FETE LÅR: Odd Berg i Hortensrittet (nå Roserittet) på midten av 1950-tallet. Foto: PRIVAT.</div>
        </div>
        <div class="media-element" data-map="3x4-large-media-only">
            <img width="576" height="768" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-1024x768/225065.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-2048x1536/225065.jpg" />
        </div>
        <div class="media-element" data-map="3x4-small">
            <img width="460" height="613" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-460x748/225065.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-920x1496/225065.jpg" />
            <div class="alf-is-removable overlay overlay-bottom overlay-caption">FETE LÅR: Odd Berg i Hortensrittet (nå Roserittet) på midten av 1950-tallet. Foto: PRIVAT.</div>
        </div>
        <div class="media-element" data-map="3x4-small-media-only">
            <img width="460" height="613" data-src="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-460x748/225065.jpg" data-src-2x="http://touch.vg.no/out/images/article/2012/11/10/20298162/1/box-920x1496/225065.jpg" />
        </div>
    </figure>
    <p>– Nei, jeg merket ingen forskjell. Om det var dop, aner jeg ikke. Men jeg var nødt til å ta det, sier han i dag.</p>
    <p>I utlandet opplevde han at syklister brukte skitne triks for å komme seg frem i feltet. En gang satt Berg i en klynge av syklister og tråkket for harde livet under det årlige Fredsrittet, som gikk fra Polens hovedstad Warszawa til Praha i Tsjekkia.</p>
    <p>Like før spurten startet, fikk Berg en albue i kjeften av en tysker. Blodet silte og resten av feltet raste av sted. Hele kvelden satt han i tannlegestolen og pønsket ut en hevn. Dagen etter tråkket han side ved side med tyskeren. Og så, rett før feltet
        skulle inn en port til et stadion og starte spurten, grep Berg sjansen. Han krysset like foran tyskeren, som stupte over bakhjulet hans. Tyskeren måtte løpe inn til mål, lenge etter at feltet hadde kommet inn.</p>
    <p>– Morgenen etter kommer han bort til meg mens jeg spiste frokost. «Gode kamerat», sa han. Det var 1-1, og vi hadde skværet opp, forteller Berg og ler.</p>
    <p><strong>LAURBÆRKRANS PÅ HAVET:</strong> Selv om det kanskje var lite doping i norsk sykkel på 1950-tallet, var det nok av kameraderi, ifølge Berg.</p>
</article>
```

## Building blocks

An article is broken down into two types of elements:
 * [Figures](Figure) which are placed inside [containers](Container)
 * [Blocks](Block) which are placed inside [regions](Region)

[Read more about building templates](Building-templates)