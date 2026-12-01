# Jarvis per Home Assistant

[![Offrimi un caffè](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇬🇧 [Read in English](README.md)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024%2B-18bcf2)
[![Home Assistant Marketplace](https://img.shields.io/badge/Marketplace-custom%20repository-41BDF5)](https://www.home-assistant.io/)
![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-4d6bfe)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776ab)
![Licenza](https://img.shields.io/badge/licenza-MIT-2a6e4e)

Un assistente in stile Jarvis per [Home Assistant](https://www.home-assistant.io/),
con [DeepSeek](https://platform.deepseek.com/) come cervello. Gli scrivi o gli
parli da Assist: comanda la casa, ti dice in che stato è e risponde alle domande
con il tono di un maggiordomo inglese.

Stato: versione 0.4.0, primo dei quattro pezzi previsti (vedi
[Cosa arriverà](#cosa-arriverà)).

## Cosa fa

- **Comanda la casa:** luci, clima, tapparelle, prese, scene e script che esponi
  ad Assist.
- **Dice lo stato della casa:** temperature, porte, consumi, presenze.
- **Conversa:** domande generali, spiegazioni, calcoli.
- **Risponde da solo, senza DeepSeek:** ora, data, meteo e timer. È più
  rapido, non costa nulla e funziona anche senza internet.
- **Non fa danni:** tapparelle e valvole si muovono solo dopo un tuo "sì";
  serrature, allarme, cancelli e garage non si comandano mai a voce.
- **Risponde a più nomi:** scegli tu le parole d'invocazione, per esempio
  "Jarvis", "Alfredo", "mbare".

## Cosa serve

- Home Assistant 2026.9.0 o successivo.
- Marketplace di Home Assistant (2026.11 o successivi).
- Una API key di DeepSeek, da creare su
  <https://platform.deepseek.com/api_keys>.

## Installazione

### Dal Marketplace di Home Assistant (consigliato)

1. Apri **Impostazioni → Marketplace**.
2. Scegli **Add from link** in alto a destra.
3. Incolla `https://github.com/iAlias/ha-jarvis` e premi **Add** (tipo **Integration**, se richiesto).
4. Apri **Jarvis**, premi **Installa** e riavvia se richiesto.
5. **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Jarvis**, poi incolla la API key di DeepSeek.

Con Home Assistant 2026.10 o precedenti si usa HACS: **Repository personalizzati**, categoria **Integration**.

Jarvis controlla la chiave e si configura da solo. Se Home Assistant ha già un
motore di riconoscimento vocale e uno di sintesi vocale, crea anche l'assistente
vocale "Jarvis". Altrimenti ti mostra una notifica con i passaggi per aggiungerlo
a mano.

## Uso

Apri Assist dall'app o dal browser, scegli l'assistente **Jarvis** e scrivi,
oppure premi il microfono:

- "Accendi la luce del salotto"
- "Che temperatura c'è in camera?"
- "mbare, spegni tutto"
- "Spiegami cos'è un buco nero"

Jarvis vede e comanda solo i dispositivi che esponi tu in **Impostazioni →
Assistenti vocali → Esponi**.

## Sicurezza dei comandi

| Dispositivi | Cosa fa Jarvis |
|---|---|
| Serrature, allarme, cancelli, garage, porte motorizzate | Non li comanda mai a voce: ti rimanda all'app. Può dirti in che stato sono. |
| Tapparelle, tende, valvole | Ti chiede conferma ("Apro la tapparella del salotto?") e le muove solo se rispondi "sì". |
| Tutto il resto | Esegue subito. |

Gli script esposti ad Assist non passano da questo controllo: se uno apre il
cancello, non esporlo.

## Il pulsante Jarvis

L'integrazione aggiunge alle dashboard la card **Jarvis**: un pulsante che apre
l'ascolto al tocco, senza dire la parola d'attivazione. Lo premi e parli:
"aggiornami sulla casa".

Per aggiungerla: modifica la dashboard → **Aggiungi scheda** → cerca **Jarvis**.
In YAML basta:

```yaml
type: custom:jarvis-card
```

Opzioni, tutte facoltative:

| Opzione | A cosa serve |
|---|---|
| `name` | Il nome mostrato sotto il pulsante. |
| `pipeline_id` | L'assistente da aprire. Se manca, la card usa quello collegato a Jarvis. |
| `color` | Il colore del pulsante, per esempio `#ff7043`. |

Nell'app di Home Assistant il pulsante apre l'ascolto dell'app. Nel browser il
microfono funziona solo se Home Assistant è raggiunto in HTTPS.

## Impostazioni

Apri **Impostazioni → Dispositivi e servizi → Jarvis → Configura**.

| Campo | A cosa serve |
|---|---|
| Parole d'invocazione | I nomi con cui lo chiami. Ne serve almeno uno. |
| Personalità | Il carattere e lo stile delle risposte. Accetta i template di Home Assistant. |
| Modello | `deepseek-flash` è veloce ed economico; `deepseek-v4-pro` è più capace ma più lento. |
| Strumenti | Lascia **Assist** per fargli leggere e comandare la casa. Se lo togli, conversa soltanto. |

Le modifiche valgono dalla richiesta successiva, senza riavviare.

## Costi

Paghi DeepSeek a consumo. Con `deepseek-flash` una richiesta tipica costa meno di
un centesimo di dollaro. I prezzi aggiornati sono su
<https://api-docs.deepseek.com/quick_start/pricing>.

## Riservatezza

DeepSeek riceve le tue frasi, le risposte, i nomi e gli stati dei dispositivi che
esponi ad Assist e gli esiti delle azioni. Non riceve audio, credenziali di Home
Assistant o dispositivi non esposti. La API key resta nell'archivio di Home
Assistant e non viene scritta nei log.

## Se qualcosa non va

| Cosa succede | Cosa fare |
|---|---|
| "La API key non è valida" | Controlla di averla copiata per intero, oppure creane una nuova. |
| Jarvis dice che il credito è esaurito | Ricarica il credito su DeepSeek. |
| Jarvis dice che non riesce a collegarsi | Controlla la connessione a internet di Home Assistant e riprova. |
| Home Assistant chiede di riconfigurare Jarvis | La chiave è stata revocata: inseriscine una nuova. |
| Jarvis non trova un dispositivo | Esponilo in Impostazioni → Assistenti vocali → Esponi. |
| Manca l'assistente "Jarvis" | Impostazioni → Assistenti vocali → Aggiungi assistente, e scegli Jarvis come agente di conversazione. |

Per i dettagli tecnici di un errore guarda **Impostazioni → Sistema → Registri**
e cerca `jarvis`.

## Cosa arriverà

1. **Nucleo** (questa versione): cervello, impostazioni, casa e conversazione.
2. **Orecchie PC:** programma per Windows con ascolto continuo, invocazione a
   voce con le tue parole e comandi per il PC.
3. **Orecchie HA:** invocazione a voce con le tue parole dai dispositivi vocali
   collegati a Home Assistant.
4. **Sicurezza:** avviso quando un nuovo dispositivo si collega a Jarvis o alla
   rete di casa.

In questa versione le parole d'invocazione sono già riconosciute nella frase, ma
il microfono si attiva ancora con il pulsante di Assist.

## Sviluppo

```
uv venv .venv --python 3.14
uv pip install --python .venv/Scripts/python.exe -r requirements_local.txt
.venv/Scripts/python -m pytest tests/unit
```

I test in `tests/unit` non dipendono da Home Assistant e girano ovunque. Quelli
in `tests/ha` richiedono Linux e girano su GitHub Actions a ogni modifica.

Design e piano sono in `docs/superpowers/`.

## Licenza

[MIT](LICENSE)
