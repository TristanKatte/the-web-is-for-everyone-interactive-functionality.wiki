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



