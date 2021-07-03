# Media Queries
Media Queries worden vaak gebruikt voor het responsive maken van websites. Door media queries kan je makkelijk op een bepaalde grootte de font size aanpassen zodat het er op de telefoon ook nog mooi uitziet. Dat kan bijvoorbeeld met de volgende code:
```
@media only screen and (max-width: 600px) {
  body {
    font-size: 1em;
  }
}
```
Alleen kun je veel meer dan dit met mediaqueries. Hierom zal ik eerst toelichten wat je met de basis variant van media queries kan en vervolgens verschillende opties van media queries toelichten die niet veel mensen kennen.


## Min en max width
Hoe werkt het min en max width nou? Het is makkelijk door elkaar te halen hoe dat precies werkt en welke je moet gebruiken. Je moet het als volgt zien. De website begint altijd bij 0. Gebruik je max-width: 600px? Dan zeg je dat de code van de media query alleen uitgevoerd worden t/m 600px maximaal. Alles tussen 0px en 600px.  
Gebruik je min-width:1100px? Dan zeg je dat de code van de media query alleen uitgevoerd moet worden wanneer de schermbreedte minimaal 1100px is of groter.


![Media Queries](https://kinsta.com/nl/wp-content/uploads/sites/7/2020/09/media-queries.png)
Media queries voor desktop, tablet, smartphone. (2020, 1 oktober). [Foto]. https://kinsta.com/nl/blog/responsief-webdesign/

## Er is meer!
Media queries worden vaak voor het responsive maken gebruikt alleen je kan ze voor meer cases gebruiken. Zo kan je ook zeggen
```
@media print {
  body {
    font-size: 1em;
  }
}
```
Nu gebruik je print-style-sheets. Hierbij zeg je tegen de browser. Als je de webpagina print, voer dan de volgende CSS uit. Hierbij kan je de pagina anders stylen voor A4 papier. Je kan met @media print ook gebruik maken van centimers om zo alles perfect uit te lijnen.

## Dark mode
Je kan ook gebruik maken van de volgende media query:
```
@media (prefers-color-scheme: dark) {
  button  { 
         background: grey;  
   }
  header  { 
         background: black; 
   }
}
```
Hierbij geef je mee aan je CSS dat zodra de gebruiker dark mode aan heeft op zijn device, voer dan de volgende kleuren uit voor bepaalde elementen. Dit is zeer gebruikersvriendelijk. Hierdoor ziet de gebruiker namenlijk jouw website met donkere elementen wat hij graag wilt zien omdat hij dat heeft aangegeven aan zijn systeem.   


## Motion   
Je kan ook hetzelfde als hierboven doen maar dan met ipv "prefers-color-scheme" "prefers-reduced-motion" gebruiken. Hierdoor zeg je "Zodra de gebruiker geen motion wilt zien op websites, voer dan de volgende code uit". Dit kan je gebruiken om bijvoorbeeld animaties uit te zetten op je pagina zodra een gebruiker geen motion wilt zien. Hierdoor geef je een prettige ervaring voor de gebruiker.   

## Contrast
Evenals de aanpassing van "prefers-reduced-motion" kan je met dezelfde code ook "prefers-contrast" meegeven. Hierbij kan je 3 properties meegeven. No preference, High of Low. No preference is voor gebruikers die geen voorkeur hebben aangeven. High is voor gebruikers die een hoger contrast willen zien en Low voor gebruikers die een lagere contrast wensen. Zo kan je bijvoorbeeld voor mensen die een hogere contrast wensen knoppen op je website een andere kleur geven.
```
button{
  background-color: #0958d8;
  color: #fff;
}

@media (prefers-contrast: high) {
  button{
    background-color: #0a0db7;
  }
}

```

## Was dat alles?
Dit is nog lang niet alles. Je hebt veel meer media queries die je kan gebruiken om de gebruikersvriendelijkheid op je website te verhogen. Bekijk het volgende artikel van MDN voor nog meer media queries.  
https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries.   
Media queries zijn dus niet alleen maar voor responsiveness maar ook voor gebruikersvriendelijkheid.

### Disclaimer
Dit artikel is gemaakt op basis van de contexten die gekozen moesten worden voor het vak CSS To The Rescue. Zie de contexten hier:  
https://cmda-minor-web.github.io/css-to-the-rescue-2021/index.html
Verders heb ik de volgende bron gebruikt ter ondersteuning:
Galante, A. (2021, 26 mei). A Complete Guide to CSS Media Queries. CSS-Tricks. https://css-tricks.com/a-complete-guide-to-css-media-queries/

