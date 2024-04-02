# 3 Componenten

Voor de deeltaak Progressive Enhancement was het de bedoeling dat je minimaal 3 componenten maakte in verschillende UI lagen, zodat het ten alle tijden functioneert. De componenten die ik heb gemaakt zijn: Carrousel, hamburgermenu en tabs.

## Carrousel

Het carrousel wat ik heb gemaakt is opgebouwd uit een section met daarbinnen meerdere article elementen. Deze heb ik vervolgens gestijld met de huisstijlkleuren van FDND en heb ik zowel scroll-snap-type erin verwerkt als knoppen (die ik niet functioneel heb kunnen maken) en overflow auto, zodat er ten alle tijden een scrollbar zichtbaar is. Door middel van de pijltoetsen kan je door het carrousel scrollen als met de scrollbar die zichtbaar is.

```
                        section {
                                display: flex;
                                font-size: 2.5em;
                                font-weight: bold;
                                font-style: italic;
                                text-align: center;
                                overflow-x: auto;
                                scroll-snap-type: x mandatory;
                                word-wrap: break-word;
                                
                        }
```

## Hamburgermenu

Het hamburgermenu wat ik heb gemaakt had al een ul element meegekregen die ik binnen een nav element heb geplaatst. Naast de li elementen zit er ook een svg in de nav die het menu sluit als erop wordt geklikt. Als het menu wordt geopend, komt er een filter die het article element verduistert en weer licht maakt op het moment dat het menu wordt gesloten. Dit wordt gedaan door client-side Javascript wat hieronder staat:

```
                <script type="module">
                        /* Schrijf hier eventueel je client-side JavaScript */
                        const menu = document.querySelector('nav')
                        const button = document.querySelector('.fdnd-button')
                        const close = document.querySelector('path')
                        const filterdiv = document.querySelector('main div:first-child')


                        button.addEventListener('click', function(){
                        menu.classList.add('show');
                        filterdiv.classList.toggle('filter');
});


                        close.addEventListener('click', function(){
                        menu.classList.remove('show')
                        filterdiv.classList.remove('filter');
});










                        /* Hint: dit component kan volledig met CSS, maar met JS kun je 'm helemaal afmaken */
                </script>
```

## Tabs

Als laatste component heb ik tabbladen gemaakt met behulp van de :target pseudo-class in css. Hierdoor kan ik zowel klikken als met de tab toets navigeren door 4 tabbladen. Daarnaast heb ik ook een a element toegevoegd die steeds leid naar de volgende tab.

```
                article.tabs section {
                        position: absolute;
                        display: block;
                        top: 1.8em;
                        left: 0;
                        width: 100%;
                        height: 100%;
                        padding: 2em;
                        background-color: #ddd;
                        border-radius: 0;
                        z-index: 0;
                }


                article.tabs section:first-child {
                        z-index: 1;
                }


                article.tabs section h2
{
                        position: absolute;
                        font-size: 1.1em;
                        font-weight: bold;
                        width: 190px;
                        height: 1.8em;
                        top: -1.9em;
                        left: -0.1em;
                        padding: 1.3;
                        margin: 0;
                        color: var(--blue);
                        background-color: #ddd;
                        border-radius: 5px 5px 0 0;
                        
}


                .tabs section:nth-child(2) h2
                {
                        left: 192px;
                }


                article.tabs section:nth-child(3) h2
                {
                        left: 394px;
                }


                article.tabs section:nth-child(4) h2
                {
                        left: 590px;
                }


                article.tabs section h2 a
{
                        display: block;
                        width: 100%;
                        line-height: 1.8em;
                        text-align: center;
                        text-decoration: none;
                        color: inherit;
                        outline: 0 none;
}


article.tabs section:target,
article.tabs section:target h2
{
        color: #333;
        background-color: #fff;
        z-index: 2;
        border: 2px solid var(--blue);
        border-bottom: none;
}


article.tabs section,
article.tabs section h2
{


        transition: all 500ms ease;
}
```

### Html van tabs
```
                <section id="tab1">
                        <h2><a href="#tab1">Docenten</a></h2>
                        <p>
                        <ol>
                                <li>Berat Zekaj</li>
                                <li>Charley Muhren</li>
                                <li>Cyd Stumpel</li>
                                <li>Dorien Drees</li>
                                <li>Joost Faber</li>
                                <li>Justus Sturkenboom</li>
                                <li>Koop Reijnders</li>
                                <li>Krijn Hoetmer</li>
                                <li>Sanne 't Hooft</li>
                                <li>Suus ten Voorde</li>
                        </ol>
                </p>
                        <p class="tabnav"><a href="#tab2">next ➧</a></p>
                </section>
```



