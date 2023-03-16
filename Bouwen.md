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