## Tutorial - Napredno Softversko Inženjerstvo

> Projekat za potrebe predmeta Napredno Softversko Inženjerstvo na Master studijama Elektronskog fakulteta u Nišu. 

# Sadržaj

- [Sadržaj](#sadržaj)
- [Uvod](#uvod)
- [Osnovni pojmovi](#osnovni-pojmovi)
  - [Veliki jezički model](#veliki-jezički-model)
  - [Tokeni i tokenizacija](#tokeni-i-tokenizacija)
  - [Embeddings](#embeddings)
  - [Pažnja](#pažnja)
  - [Kontekstni prozor](#kontekstni-prozor)
  - [Temperatura i uzorkovanje](#temperatura-i-uzorkovanje)
  - [Halucinacije i nedeterminizam](#halucinacije-i-nedeterminizam)
  - [Prompt i prompt inženjering](#prompt-i-prompt-inženjering)
- [Preduslovi i troškovi](#preduslovi-i-troškovi)
- [Praktični rad](#praktični-rad)
- [Ograničenja](#ograničenja)
- [Upotreba AI-ja](#upotreba-ai-ja)
- [Zaključak](#zaključak)
- [Reference](#reference)


# Uvod
Cilj ovog rada jeste predstavljanje osnovnih pojmova, termina i koncepata koje svaki korisnik AI alata treba da zna. Prilikom korišćenja različitih AI alata, susrećemo se sa mnogim terminima – token, prompt, halucinacije itd. Često prelazimo preko značenja ovih pojmova i slepo koristimo ono što nam alat pruža, bez da se zapitamo kako i zašto on nešto radi, kreira, generiše... Zato se može dogoditi da nismo zadovoljni rezultatom koji dobijemo od velikog jezičkog modela, a da zapravo i ne razumemo zašto je on loš, da li je problem u alatu ili u načinu na koji smo mi predstavili problem za koji tražimo rešenje.  

Poznavanje pojmova kao što su prompt, token, uzorkovanje, temperatura, kontekstni prozor i slično nam pomaže da razumemo jezik velikog jezičkog modela i kako on u pozadini radi. Na taj način povećavamo šanse da od njega dobijemo ono što nam je zapravo potrebno, time što ćemo promeniti način na koji predstavljamo naš problem. Oblikovanjem komunikacije sa modelom u skladu sa načinom njegovog internog rada nam obezbeđuje kvalitetniju interakciju sa njim kao i kvalitetnije i primerenije odgovore na naša pitanja.  

U prvom delu rada prikazani su upravo najznačajniji pojmovi i koncepti koje korisnici treba da znaju. Opisani su tokeni i proces tokenizacije, promptovi, proces embedding-a, temperatura i uzorkovanje, pažnja, kontekstni prozori, zatim halucinacije i nedeterminizam koji uzrokuje mogućnost da za isti prompt dobijamo različite odgovore, i na kraju proces prompt inženjeringa.  

Kroz praktične primere predstavljene korišćenjem modela qwen2.5-coder:1.5b dodatno ćemo se upoznati sa prethodno opisanim konceptima. Biće prikazano poređenje procesa tokenizacije za različite jezike, kao i primeri haluciniranja modela sa načinima otkrivanja ovakvih pojava. Takođe, biće prikazan i uticaj temperature na dobijeni odgovor kroz više uzastopnih zahteva za generisanjem iste funkcije. Dati su i preduslovi i procenjeni troškovi za korišćenje datog modela kao i njegova ograničenja.  

Na kraju, navedeni su načini na koje je AI korišćen za potrebe realizacije ovog projekta, i šta smo na osnovu svega mogli da zaključimo. 

# Osnovni pojmovi

Korišćenjem LLM-ova susrećemo se sa različitim pojmovima i konceptima kao što su token, halucinacija, prompt ili kontekst. Za neke od njih možemo intuitivno pretpostaviti šta znače dok su nam ostali potpuna misterija. U ovom delu biće opisano šta zapravo predstavljaju neki od najznačajnijih pojmova i termina koji se vezuju za LLM-ove. To su:
1. Veliki Jezički Model (LLM)
2. Tokeni i tokenizacija
3. Embeddings
4. Pažnja
5. Kontekstni prozor
6. Temperatura i uzorkovanje
7. Halucinacije i nedeterminizam
8. Prompt i prompt inženjering

## Veliki jezički model
Kako navodi [[1]][ibm], veliki jezički model (eng. Large Language Model - u nastavku LLM) predstavlja kategoriju modela dubokog učenja, treniranog nad ogromnom količinom podataka, tako da mogu da razumeju i generišu prirodni jezik i druge vrste sadržaja kao i da ispunjavaju različite vrste zadataka. LLM-ovi su izgrađeni nad specifičnom arhitekturom neuronskih mreža poznatom kao transformer, koja je odlična kada je u pitanju razumevanje teksta i određivanje paterna u istom.  
Često se upotrebljavaju termini AI i LLM kao da su u pitanju sinonimi. Ipak, to nije slučaj, i važno je napomenuti hijerarhiju koja je prisutna, a koja je prikazana na slici 2.1a. LLM je podskup oblasti dubokog učenja, koji je podskup oblasti mašinskog učenja, a koja sama predstavlja jednu od grana veštačke inteligencije.

![Odnos AI i LLM][ilustracijaLLM]

Kako zapravo radi LLM:  
Tokom treniranja nad velikim skupovima tekstualnih i kodnih podataka, LLM uči statističke obrasce, sintaksu i semantičke veze u jeziku. Kada korisnik pošalje upit (prompt), ulaz se najpre razlaže na tokene i mapira u numeričke reprezentacije, nakon čega transformer arhitektura kroz mehanizam pažnje (attention) sagledava kontekst i odnose između tokena. Na izlazu model formira raspodelu verovatnoća za naredni token, a postupkom uzorkovanja (sampling) bira jedan token, dodaje ga na dosadašnji niz i proces ponavlja korak po korak dok se ne formira ceo odgovor. Ovakav način rada čini LLM izuzetno dobrim za prepoznavanje obrazaca i generisanje smislenog teksta ili koda, ali istovremeno znači da on predviđa verovatne nastavke na osnovu naučenih obrazaca, a ne proverava činjenice ili izvršava kod kao kompajler.

## Tokeni i tokenizacija

Kada korisnik unese zahtev LLM-u (kroz prompt, o kome će biti reči kasnije), taj zahtev se prvo „razbija“ na manje delove koji se zovu tokeni [[2]][microsoftTokens]. To se vrši procesom tokenizacije od strane tokenizatora. Tokeni mogu biti:
1.	Reči
2.	Skupovi karaktera
3.	Kombinacija reči i interpunkcijskih znakova

Takođe, u procesu treniranja modela, prvo se vrši proces tokenizacije. LLM potom analizira semantičke odnose između tokena – npr. koliko se često koriste zajedno ili da li se koriste u zajedničkom kontekstu. Skup tokena nad kojima se LLM trenira naziva se njegovim vokabularom. Nakon treniranja, LLM koristi ove analize kako bi predvideo naredne tokene izlaznog teksta, tj. rešenja. Najčešći modeli tokenizacije su:
1.	Tokenizacija reči – podela teksta na reči u odnosu na neki razdelnik (eng. delimiter)
2.	Tokenizacija karaktera – tekst se deli na individualne karaktere
3.	Tokenizacija podreči – tekst se deli na podreči ili skupove karaktera

Evo par primera tokenizovanih tekstova od strane GPT modela [[3]][tokenizerOpenAI], koji koristi treći model tokenizacije:

> This is some sentence, and it ends with a period.
> * This
> * #is (# predstavlja blanko znak iz teksta)
> * #some
> * #sentence
> * ,
> * #and
> * #it
> * #ends
> * #with
> * #a
> * #period
> * .
 
> number1andnumber2!
> * number
> * 1
> * and
> * number
> * 2
> * ! 

Nakon procesa tokenizacije, LLM pridodaje svakom tokenu numerički ID. Token koji se javlja više puta dobija identičan ID. Primer 2 od malopre bi dao sledeće:

> * number
>   * ID = 1  
> * 1
>   * ID = 2  
> * and
>    * ID = 3  
> * number
>   * ID = 1 (već smo se sreli s ovim tokenom)  
> * 2
>   * ID = 4  
> * !
>   * ID = 5

Reč number dobija identičan ID u obe instance pojavljivanja. Zatim, svaki sledeći novi token iz drugog teksta tokom treniranja dobija novi ID. Potom, za predstavljanje teksta LLM koristi ove ID-jeve, pa bi tekst „1and2and1“ bio predstavljen kao **[2,3,4,3,2]**. Sledeći korak je određivanje semantičkih i kontekstnih veza između tokena, što se radi korišćenjem embeddings-a, o čemu će biti više rečeno kasnije.

Nakon treniranja, tokom generisanja izlaznog teksta, LLM bira sledeći token iz svog vokabulara na osnovu embeddings-a. Ovo je iterativan proces i model nadovezuje sledeći token na prethodni niz generisanih tokena. Na taj način se izlazni tekst generiše token po token.

Pojam tokena je takođe značajan zato što AI servisi koriste naplatu zasnovanu na tokenima, ali i ograničavaju korišćenje servisa maksimalnim brojem tokena u minutu (tokens per minute - TPM). 

## Embeddings

Embedding predstavlja način reprezentovanja teksta, slika, audio snimaka i slično u vidu tačaka (ili vektora) u višedimenzionalnom koordinatnom sistemu [[4]][embeddingsIBM]. Pozicije ovih tačaka nose određena semantička značenja za LLM, na osnovu kojih on analizira zahteve i generiše odgovore. LLM na osnovu njih lako razume odnose između različitih tokena. 

Svaki embedding predstavlja vektor (niz realnih brojeva) u višedimenzionalnom prostoru, gde svaka dimenzija opisuje određenu osobinu ili karakteristiku ulaza, a broj dimenzija može dostizati i hiljadu ili više u zavisnosti od složenosti podataka.  Primer jednog vektora:  
**[142, 34, 323, ..., 6452]**  

Što su dva vektora bliža u tom prostoru, to su odgovarajući pojmovi, npr. rečenice ili isečci koda semantički srodniji, pri čemu se sličnost najčešće meri kosinusnom sličnošću ili euklidskim rastojanjem. Recimo, reči kralj i kraljica u semantički bliži jedno drugom, neko kralj i kuća, pa su i odgovarajući vektori ovih pojmova bliži.

![Odnos Kralj, Kraljica, Kuća][ilustracijaEmbeddings]

Za razliku od ranijih statičkih reprezentacija koje su svakoj reči dodeljivale jedan fiksni vektor nezavisno od okruženja, moderni modeli zasnovani na transformer arhitekturi formiraju kontekstualne embedding-e koji zavise od okolnih tokena u sekvenci.

## Pažnja

Mehanizam pažnje (attention) a posebno samopažnje (self-attention) je glavna karakteristika transformer arhitekture u LLM-u [[5]][attentionIBM]. Ovaj mehanizam omogućava modelu da tokom obrade sekvenci tokena proceni koji su drugi tokeni najrelevantniji za razumevanje svakog pojedinačnog tokena i da na osnovu toga obogati njegovu reprezentaciju dodatnim kontekstom. Raniji modeli su obrađivali tokene isključivo sekvencijalno, dok samopažnja omogućava da se uzmu u obzir i odnosi između udaljenijih tokena u sekvenci.

Svaki token se pomoću naučenih težinskih matrica projektuje u 3 vektora:
1.	**Query** – šta ovaj token „traži“
2.	**Key** – kakvu informaciju ovaj token „nudi“
3.	**Value** – sama informacija koja se prenosi

Porede se query vektor jednog tokena sa key vektorima svih tokena i tako se dobijaju skorovi sličnosti. Ovi skorovi se potom normalizuju (softmax) u težine pažnje (attention weights) i one se koriste za kreiranje nove reprezentacije (novog vektora) tokena.

Ovaj mehanizam je koristan u sledećim situacijama:
* **Višeznačna reč u rečenici**  
  Reč bark u tekstu o psima dobija veću težinu pažnje od ostalih reči, pa se njena reprezentacija pomera ka značenju lajanje, dok u tekstu o drveću dobija kontekst kore drveta/stabla.
*	**Udaljena referenca u tekstu ili kod**  
  U dužem zahtevu ili funkciji, zamenica ili promenljiva koja se kasnije javlja, kroz self-attention direktno „povezuje“ definiciju ili entitet koji se pojavio ranije.

## Kontekstni prozor
> TODO
## Temperatura i uzorkovanje
> TODO
## Halucinacije i nedeterminizam
> TODO
## Prompt i prompt inženjering
> TODO

# Preduslovi i troškovi
> TODO
# Praktični rad
> TODO
# Ograničenja
> TODO
# Upotreba AI-ja
> TODO
# Zaključak
> TODO

# Reference  

[ilustracijaEmbeddings]: https://github.com/ristovski311/Tutorial_NSI/blob/main/ilustracije/embeddings.png
[ilustracijaLLM]: https://github.com/ristovski311/Tutorial_NSI/blob/main/ilustracije/LLM.png  
[ibm]:  https://www.ibm.com/think/topics/large-language-models
[microsoftTokens]: https://learn.microsoft.com/en-us/dotnet/ai/conceptual/understanding-tokens
[tokenizerOpenAI]: https://platform.openai.com/tokenizer
[embeddingsIBM]: https://www.ibm.com/think/topics/embedding
[attentionIBM]: https://www.ibm.com/think/topics/attention-mechanism