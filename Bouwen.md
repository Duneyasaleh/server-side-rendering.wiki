Ik ben begonnen met het definiëren van de routes voor de overzichtspagina (index), Stekjes page en stekje page. Dit wordt weergegeven in het volgende codefragment:

```
app.get('/', (request, response) => {
   fetchJson(url).then((data) => {
     response.render('index', data)
     })
    
    })

 app.get('/stekjes', function (request, response) {
  let stekjesUrl = url+'/stekjes'
   fetchJson(stekjesUrl).then((data) => {
    response.render('stekjes',data)
     })
  
})
app.get('/stekje', function (request, response) {
  let slug = request.query.stekjeSlug || 'scindapsus'
  let stekjeUrl = url +'/stekje?slug='+ slug
   fetchJson(stekjeUrl).then((data) => {
    response.render('stekje', data)
     })
  
})
```

daarna was ik bezig gewest met het opzetten van de php-structuur naar de HTML-structuur (ejs + nodejs erbij). 

```
<section class="plant-box" >
    <% stekjes.forEach(stekje => { %>
    <article class="plant-box_card" >
        <img src="/assets/Philodendron.jpeg" alt="Philodendron">
        <div class="plant-box_card-info" id="the-plants" >
            <h2><%= stekje.naam %></h2>
            <div class="plant-box_card-info-extra">
            <em><svg width="20" height="21" viewBox="0 0 20 21" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M10.7594 17.9162C10.7594 17.9162 10.3934 16.0218 7.83156 14.3378"
 stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M5.41679 11.8978L5.23875 13.7465C5.12674 14.91 5.99909 15.946 
7.16263 16.058C8.64484 16.058 9.33849 15.3334 9.44842 14.1918C9.55834 13.0501 8.72197 
12.0355 7.58031 11.9256L5.61281 11.7361C5.51407 11.7266 5.42628 11.799 5.41679 11.8978Z"
 stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M10.8436 17.8912C10.8436 17.8912 10.9933 16.5439 12.0412 15.3462"
 stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M14.4754 12.8737L14.6534 14.7224C14.7654 15.8859 13.8931 16.9219 
12.7296 17.0339C11.5879 17.1439 10.5537 16.3094 10.4438 15.1677C10.3338 14.0261 11.1702 
13.0115 12.3119 12.9015L14.2794 12.7121C14.3781 12.7026 14.4659 12.7749 14.4754 12.8737Z" stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M13 3V1M13 3V5M13 3H8.5M1 9V18C1 19.1046 1.89543 20 3 
20H17C18.1046 20 19 19.1046 19 18V9H1Z" stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M1 9V5C1 3.89543 1.89543 3 3 3H5" stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M5 1V5" stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M19 9V5C19 3.89543 18.1046 3 17 3H16.5" stroke="black" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                 <%= stekje.aanmelddatum  %></em>
                <p>je plaatst een kast in je tuin en je ruilt je plant (of stekje)...</p> 
               
        </div>
        <a href="/stekje/?stekjeSlug=<%= stekje.slug %>">Meer lezen</a>
    </div>
    </article>
    <% }) %>
</section>
```