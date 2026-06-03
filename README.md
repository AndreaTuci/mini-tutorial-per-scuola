I comandi che lancio:

Uso UV per creare un amiente virtuale per Python 3.12. L'ambiente virtuale è una buona pratica per isolare le dipendenze del progetto e garantire che le librerie installate non interferiscano con altri progetti o con il sistema operativo.

```bash
uv venv --python 3.12
```

Attivo l'ambiente virtuale creato con UV. Questo comando consente di utilizzare le librerie e le dipendenze installate all'interno dell'ambiente virtuale senza influire sul sistema globale.

```bash
source .venv/bin/activate
```

Installo Django all'interno dell'ambiente virtuale. Django è un framework web per Python che consente di sviluppare applicazioni web in modo rapido e semplice.

```bash
uv pip install django
```

Creo un nuovo progetto Django chiamato "test_project" e mi sposto nella directory del progetto. Questo comando genera la struttura di base del progetto Django, inclusi i file di configurazione e le cartelle necessarie.

```bash
django-admin startproject test_project && cd test_project
```

Creo una nuova app Django chiamata "core". In Django, un'app è una componente del progetto che gestisce una specifica funzionalità o area di interesse. Creare un'app consente di organizzare il codice in modo modulare e riutilizzabile.

```bash
python manage.py startapp core
```

Con il comando migrate applico le migrazioni al database. Le migrazioni sono un modo per gestire le modifiche al modello dei dati nel tempo, consentendo di creare, modificare o eliminare tabelle e campi nel database in modo coerente con il codice del progetto.

```bash
python manage.py migrate
```

Poi creo un superutente per accedere all'interfaccia di amministrazione di Django. Il superutente ha privilegi elevati e può gestire il sito, inclusa la creazione e la gestione di utenti, gruppi e altre risorse.

```bash
python manage.py createsuperuser
```

Infine, avvio il server di sviluppo di Django. Questo comando avvia un server web locale che consente di testare l'applicazione durante lo sviluppo. Il server è accessibile all'indirizzo [http://127.0.0.1:8000/](http://127.0.0.1:8000/), dove è possibile vedere l'applicazione in esecuzione e accedere all'interfaccia di amministrazione con le credenziali del superutente creato in precedenza.

```bash
python manage.py runserver
```

## Come funziona Django: model, view e url

Django segue il pattern **MVT** (Model–View–Template). Per aggiungere una nuova pagina o un nuovo contenuto al sito si lavora quasi sempre su tre file dell'app (qui `core`), che insieme definiscono *quali dati esistono*, *cosa succede quando si visita un indirizzo* e *come quei dati vengono mostrati*. Il flusso di una richiesta è il seguente:

```
browser  ──►  urls.py  ──►  views.py  ──►  models.py  ──►  database
   ▲            (path)      (logica)      (dati)
   │                            │
   └────────────  template HTML ◄┘  (la risposta da mostrare)
```

### 1. Il modello (`models.py`)

Il **model** descrive i dati: ogni classe diventa una tabella nel database e ogni attributo una colonna. È il punto di partenza quando si vuole gestire un nuovo tipo di contenuto (ad esempio articoli, prodotti, eventi).

```python
# core/models.py
from django.db import models

class Articolo(models.Model):
    titolo = models.CharField(max_length=200)
    testo = models.TextField()
    data_creazione = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.titolo
```

Ogni volta che si crea o si modifica un modello bisogna generare e applicare le migrazioni, così il database si aggiorna di conseguenza:

```bash
python manage.py makemigrations
python manage.py migrate
```

### 2. La view (`views.py`)

La **view** contiene la logica: riceve la richiesta dell'utente, recupera i dati tramite i model e restituisce una risposta, di solito una pagina HTML costruita a partire da un template.

```python
# core/views.py
from django.shortcuts import render
from .models import Articolo

def lista_articoli(request):
    articoli = Articolo.objects.all()
    return render(request, "core/lista_articoli.html", {"articoli": articoli})
```

### 3. Gli URL (`urls.py`)

Il file degli **url** associa un indirizzo web a una view: quando l'utente visita un certo percorso, Django sa quale funzione eseguire. Se l'app non ha ancora un suo `urls.py`, va creato e poi incluso in quello principale del progetto.

```python
# core/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("articoli/", views.lista_articoli, name="lista_articoli"),
]
```

```python
# test_project/urls.py (il file principale del progetto)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("core.urls")),
]
```

### In sintesi

Per implementare una nuova pagina o un nuovo contenuto il percorso tipico è: **definisco il dato nel model → applico le migrazioni → scrivo la view che recupera e prepara i dati → registro l'url che punta alla view → creo il template HTML che mostra il risultato**. Ogni file ha un compito preciso, e questa separazione rende il progetto ordinato e facile da estendere.

## I template HTML

Il **template** è il file HTML che decide come i dati vengono mostrati all'utente. Per convenzione i template di un'app si mettono in una sottocartella `templates/<nome_app>/` dentro l'app stessa, così Django li trova automaticamente. Per l'app `core` la struttura è quindi:

```
core/
└── templates/
    └── core/
        └── lista_articoli.html
```

Dentro un template si usa il **Django Template Language**, che aggiunge all'HTML due costrutti principali: le **variabili** `{{ ... }}`, che stampano un valore passato dalla view, e i **tag** `{% ... %}`, che eseguono logica come cicli e condizioni. I dati arrivano dal dizionario che la view passa a `render()` (il cosiddetto *context*).

```html
<!-- core/templates/core/lista_articoli.html -->
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="utf-8">
    <title>Lista articoli</title>
</head>
<body>
    <h1>Articoli</h1>

    {% for articolo in articoli %}
        <article>
            <h2>{{ articolo.titolo }}</h2>
            <p>{{ articolo.testo }}</p>
            <small>{{ articolo.data_creazione }}</small>
        </article>
    {% empty %}
        <p>Nessun articolo presente.</p>
    {% endfor %}
</body>
</html>
```

Qui `articoli` è esattamente la variabile messa nel context dalla view vista prima. Il tag `{% for %}` cicla sugli articoli, `{{ articolo.titolo }}` stampa il valore di ogni campo e `{% empty %}` definisce cosa mostrare quando la lista è vuota.

## Gestire un form con la POST nella view

Un form HTML può inviare i dati in due modi: in **GET** (i dati finiscono nell'URL, utile per le ricerche) o in **POST** (i dati viaggiano nel corpo della richiesta, l'opzione giusta quando si crea o si modifica qualcosa). Qui gestiamo il form **a mano dentro la view**, senza usare i `Form` di Django: leggiamo i valori direttamente da `request.POST`.

Lo schema classico è la stessa view che risponde sia in GET che in POST:

- se la richiesta è **GET**, la view si limita a mostrare il form vuoto;
- se la richiesta è **POST**, la view legge i dati inviati, fa le sue verifiche, salva e poi reindirizza.

```python
# core/views.py
from django.shortcuts import render, redirect
from .models import Articolo

def nuovo_articolo(request):
    if request.method == "POST":
        # leggo i valori inviati dal form; .get() evita errori se il campo manca
        titolo = request.POST.get("titolo", "").strip()
        testo = request.POST.get("testo", "").strip()

        # validazione minima fatta a mano
        if titolo and testo:
            Articolo.objects.create(titolo=titolo, testo=testo)
            # redirect dopo il POST: evita il reinvio del form col refresh
            return redirect("lista_articoli")

        # se i dati non sono validi, ri-mostro il form con un messaggio di errore
        return render(request, "core/nuovo_articolo.html", {
            "errore": "Titolo e testo sono obbligatori.",
            "titolo": titolo,
            "testo": testo,
        })

    # richiesta GET: mostro il form vuoto
    return render(request, "core/nuovo_articolo.html")
```

Va poi registrato l'url che punta a questa view, accanto a quello già esistente:

```python
# core/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("articoli/", views.lista_articoli, name="lista_articoli"),
    path("articoli/nuovo/", views.nuovo_articolo, name="nuovo_articolo"),
]
```

Infine il template con un form semplicissimo. L'attributo `method="post"` indica l'invio in POST e `action` (qui vuoto) significa "invia alla stessa pagina". Il tag `{% csrf_token %}` è **obbligatorio** in tutti i form POST di Django: inserisce un token di sicurezza contro gli attacchi CSRF, senza il quale Django rifiuta l'invio.

```html
<!-- core/templates/core/nuovo_articolo.html -->
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="utf-8">
    <title>Nuovo articolo</title>
</head>
<body>
    <h1>Nuovo articolo</h1>

    {% if errore %}
        <p style="color: red;">{{ errore }}</p>
    {% endif %}

    <form method="post" action="">
        {% csrf_token %}

        <p>
            <label for="titolo">Titolo</label><br>
            <input type="text" id="titolo" name="titolo" value="{{ titolo }}">
        </p>

        <p>
            <label for="testo">Testo</label><br>
            <textarea id="testo" name="testo">{{ testo }}</textarea>
        </p>

        <button type="submit">Salva</button>
    </form>
</body>
</html>
```

Il collegamento tra form e view sta tutto nell'attributo `name` di ogni campo: `name="titolo"` nell'HTML corrisponde a `request.POST.get("titolo")` nella view. Ripassando i valori `titolo` e `testo` nel context in caso di errore, il form si ripresenta già compilato invece di costringere l'utente a riscrivere tutto.

## Gestire CSS e JavaScript (file statici)

In Django i file che non vengono generati dinamicamente — fogli di stile, JavaScript, immagini, font — si chiamano **file statici** e sono gestiti dall'app `django.contrib.staticfiles` (già presente in `INSTALLED_APPS`). L'idea è semplice: i file stanno in cartelle apposite e Django sa come ritrovarli e servirli al browser.

Per gli asset **globali** del progetto (validi per tutto il sito) usiamo una cartella `static/` alla radice del progetto, organizzata per tipo:

```
test_project/        ← radice del progetto (dove c'è manage.py)
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── main.js
```

Perché Django guardi in questa cartella va aggiunta qualche riga in `settings.py`, in fondo alla sezione dei file statici:

```python
# test_project/settings.py

# URL pubblico da cui vengono serviti i file statici (es. /static/css/style.css)
STATIC_URL = 'static/'

# Cartelle in cui Django cerca i file statici durante lo sviluppo.
# Qui usiamo una cartella "static/" a livello di progetto per gli asset globali.
STATICFILES_DIRS = [
    BASE_DIR / 'static',
]

# Cartella di destinazione di "collectstatic" (usata in produzione).
# In sviluppo, con DEBUG=True, non serve: Django serve i file da STATICFILES_DIRS.
STATIC_ROOT = BASE_DIR / 'staticfiles'
```

A questo punto, nei template, **non** si scrive mai il percorso del file a mano: si carica il tag `{% load static %}` in cima e si usa `{% static '...' %}` per generare l'URL corretto. In questo modo, se un domani cambia `STATIC_URL` o si passa a un CDN, i template continuano a funzionare senza modifiche.

```html
{% load static %}
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block titolo %}test_project{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    {% block contenuto %}{% endblock %}

    <script src="{% static 'js/main.js' %}"></script>
</body>
</html>
```

Conviene mettere questo template in `core/templates/core/base.html` e farne il **layout base**: le altre pagine lo ereditano con `{% extends %}` e riempiono solo i blocchi, evitando di ripetere ogni volta `head`, CSS e JS.

```html
<!-- core/templates/core/lista_articoli.html -->
{% extends "core/base.html" %}

{% block titolo %}Articoli{% endblock %}

{% block contenuto %}
    <h1>Articoli</h1>
    {% for articolo in articoli %}
        <article>
            <h2>{{ articolo.titolo }}</h2>
            <p>{{ articolo.testo }}</p>
        </article>
    {% endfor %}
{% endblock %}
```

In **sviluppo** (`DEBUG = True`) non serve fare altro: con `python manage.py runserver` Django serve automaticamente i file da `static/`. Per controllare che un file venga trovato si può usare:

```bash
python manage.py findstatic css/style.css
```

In **produzione**, invece, i file statici non vengono serviti da Django ma raccolti in un'unica cartella (`STATIC_ROOT`) con il comando seguente, e poi serviti dal web server. La cartella `staticfiles/` generata è quindi un artefatto e va esclusa dal versionamento (infatti è già nel `.gitignore`):

```bash
python manage.py collectstatic
```


