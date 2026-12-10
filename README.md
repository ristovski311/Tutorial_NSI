## Tutorial - Napredno Softversko Inženjerstvo

> Projekat za potrebe predmeta Napredno Softversko Inženjerstvo na Master studijama Elektronskog fakulteta u Nišu. 

# Sadržaj

- [Sadržaj](#sadržaj)
- [Uvod](#uvod)
- [Osnovni pojmovi](#osnovni-pojmovi)
  - [Veliki jezički model](#veliki-jezički-model)
  - [Tokeni i tokenizacija](#tokeni-i-tokenizacija)
  - [Embeddings](#embeddings)
  - [Samopažnja](#samopažnja)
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
1. **Veliki Jezički Model (LLM)**
2. **Tokeni i tokenizacija**
3. **Embeddings**
4. **Samopažnja**
5. **Kontekstni prozor**
6. **Temperatura i uzorkovanje**
7. **Halucinacije i nedeterminizam**
8. **Prompt i prompt inženjering**

## Veliki jezički model
Kako navodi [[1]][ibm], veliki jezički model (eng. Large Language Model - u nastavku LLM) predstavlja kategoriju modela dubokog učenja, treniranog nad ogromnom količinom podataka, tako da mogu da razumeju i generišu prirodni jezik i druge vrste sadržaja kao i da ispunjavaju različite vrste zadataka. LLM-ovi su izgrađeni nad specifičnom arhitekturom neuronskih mreža poznatom kao transformer, koja je odlična kada je u pitanju razumevanje teksta i određivanje paterna u istom.  
Često se upotrebljavaju termini AI i LLM kao da su u pitanju sinonimi. Ipak, to nije slučaj, i važno je napomenuti hijerarhiju koja je prisutna, a koja je prikazana na slici 2.1a. LLM je podskup oblasti dubokog učenja, koji je podskup oblasti mašinskog učenja, a koja sama predstavlja jednu od grana veštačke inteligencije.

![Odnos AI i LLM][ilustracijaLLM]

Kako zapravo radi LLM:  
Tokom treniranja nad velikim skupovima tekstualnih i kodnih podataka, LLM uči statističke obrasce, sintaksu i semantičke veze u jeziku. Kada korisnik pošalje upit (prompt), ulaz se najpre razlaže na tokene i mapira u numeričke reprezentacije, nakon čega transformer arhitektura kroz mehanizam pažnje (attention) sagledava kontekst i odnose između tokena. Na izlazu model formira raspodelu verovatnoća za naredni token, a postupkom uzorkovanja (sampling) bira jedan token, dodaje ga na dosadašnji niz i proces ponavlja korak po korak dok se ne formira ceo odgovor. Ovakav način rada čini LLM izuzetno dobrim za prepoznavanje obrazaca i generisanje smislenog teksta ili koda, ali istovremeno znači da on predviđa verovatne nastavke na osnovu naučenih obrazaca, a ne proverava činjenice ili izvršava kod kao kompajler.

## Tokeni i tokenizacija

Kada korisnik unese zahtev LLM-u (kroz prompt, o kome će biti reči kasnije), taj zahtev se prvo „razbija“ na manje delove koji se zovu tokeni [[2]][microsoftTokens]. To se vrši procesom tokenizacije od strane tokenizatora. Tokeni mogu biti:
1.	**Reči**
2.	**Skupovi karaktera**
3.	**Kombinacija reči i interpunkcijskih znakova**

Takođe, u procesu treniranja modela, prvo se vrši proces tokenizacije. LLM potom analizira semantičke odnose između tokena – npr. koliko se često koriste zajedno ili da li se koriste u zajedničkom kontekstu. Skup tokena nad kojima se LLM trenira naziva se njegovim vokabularom. Nakon treniranja, LLM koristi ove analize kako bi predvideo naredne tokene izlaznog teksta, tj. rešenja. Najčešći modeli tokenizacije su:
1.	**Tokenizacija reči** – podela teksta na reči u odnosu na neki razdelnik (eng. delimiter)
2.	**Tokenizacija karaktera** – tekst se deli na individualne karaktere
3.	**Tokenizacija podreči** – tekst se deli na podreči ili skupove karaktera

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

## Samopažnja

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
Kontekstni prozor je jedna od najznačajnijih karakteristika LLM-a [[6]][contextWindowDataNorth]. On ograničava količinu teksta koju model može odjednom da pročita i da nad njim razmišlja. Veličina kontekstnog prozora se meri u tokenima. Veći kontekstni prozor omogućava modelu da obradi duže ulazne tekstove i da uključi veću količinu informacija u svaki izlaz. On se može zamisliti kao radna memorija modela. Kada konverzacija, dokument ili neki kod prevaziđe veličinu kontekstnog prozora modela, mora biti sumarizovan ili skraćen kako bi model nastavio da radi sa njima.

Važno je napomenuti da kontekstni prozor obuhvata trenutni korisnički upit, generisani odgovor od modela, istoriju razgovora ali i takozvani „sistemski promptovi“ koji dodatno diriguju njihovo ponašanje i tok razgovora koji su uglavnom nevidljivi za korisnika.

Uz veći kontekstni prozor obezbeđuju se veća preciznost, smanjena pojava halucinacija (o kojima ćemo govoriti kasnije), koherentniji odgovori, duže konverzacije i mogućnost analize veće količine podataka odjednom. Ipak, mana je što njegovim povećanjem takođe rastu i potrebe za značajnijom komputacionom moći, a time i troškovi i cene.

Na slici 2.5a prikazana je poruka ispunjenosti kontekstnog prozora chatbota ChatGPT.

![Context window full][contextWindillustracija]

Razvoj kontekstnog prozora postaje jasan ako uzmemo u obzir da se 2024. godine kontekstni prozor od 32 hiljade tokena smatrao velikodušnim, dok je u 2026. godini standardna veličina prozora za napredne modele velikih kompanija oko 1 milion tokena. Najnapredniji kontekstni prozor nudi Llama 4 Scout kompanije Meta, sa oko 10 miliona tokena.

Postojanje kontekstnog prozora neophodno je upravo zbog karakteristike samopažnje modela koju smo pomenuli ranije [[7]][contextWindowIBM]. Kako bi model mogao da poredi uticaj značenja tokena na ostale, treba postojati ograničeni opseg tokena koji se razmatra kako bi izračunavanja bila izvodljiva.

## Temperatura i uzorkovanje
Temperatura predstavlja parametar za podešavanje izlaza LLM-a [[8]][temperatureIBM]. Ona kontroliše slučajnost (randomness) teksta koji LLM generiše kao izlaz. Kao što je već pomenuto, LLM generiše izlaz token po token. Kada treba da predvidi naredni token, on to radi pomoću raspodele verovatnoća svih tokena. Svaki token ima vrednost verovatnoće između 0 i 1, tako da je suma verovatnoća svih tokena ukupno 1 (softmax raspodela verovatnoća). Parametar temperature upravo modifikuje ovu raspodelu verovatnoća. Kada je temperatura niska (npr. 0–0.2), najverovatnije će kao sledeći token biti odabran jedan od tokena sa najvećom vrednošću verovatnoće. Visoka temperatura (npr. 0.8-1.0+) povećava šansu da model odabere za sledeći token neki od tokena sa nižom vrednošću verovatnoće. Drugim rečima, visoka temperatura povećava slučajnost izlaznih tokena pa i izlaza u celini.

Karakteristika različitih temperatura nam omogućava da podešavamo rad modela našim potrebama. Na primer, ako je u pitanju rad na tehničkoj dokumentaciji, gde su nam značajnija preciznost i tačnost informacija, koristićemo nisku temperaturu. Sa druge strane, ako nam je potrebno više kreativnosti i nepredvidivosti u izlazu, recimo brainstorming novih ideja, onda možemo povećati temperaturu modela.

Pored temperature, na proces izbora narednog tokena utiču i drugi parametri:
1. **do_sample**  
true/false parametar koji određuje da li model vrši uzorkovanje. **Uzorkovanje** je proces gde model za naredni token izlaza ne bira uvek baš onaj token s najvećom vrednošću verovatnoće, već uvodi raznovrsnost u izboru – bira jedan od k najverovatnijih tokena. Neophodno je da on bude true kako bismo radili sa temperaturom.
2. **top_k**  
broj tokena sa najvećom verovatnoćom koji se razmatraju prilikom procesa uzorkovanja
3. **top_p**  
ograničava model da prilikom uzorkovanja odabere samo one tokene čija je zbirna vrednost verovatnoće veća od zadate vrednosti

## Halucinacije i nedeterminizam
Halucinacija predstavlja slučaj kada model pouzdano generiše odgovor koji nije tačan [[9]][hallucinationsOpenAI]. To može uključivati generisanje netačnih informacija, navođenje nepostojećih istraživanja ili URL-ova kao i netačne detalje i informacije o ljudima, događajima i slično [[10]][hallucinationsIBM]. Recimo, model u odgovoru generiše netačan datum rođenja nekog naučnika ili se pozove na tekst sa 
nekog sajta koji ne postoji.

OpenAI istraživanje navodi kako je razlog iza pojave halucinacija činjenica da standardno treniranje modela kao i evaluacije nagrađuju pogađanje modela umesto priznavanja nesigurnosti. Oni to porede sa situacijom testa sa ponuđenim odgovorima – bolje je zaokružiti bilo koji odgovor ukoliko ne znamo tačan, nego ne zaokružiti nijedan – veća je šansa da smo tačno odgovorili. Jedan od načina za borbu protiv halucinacija jeste da se nagrađuju odgovori koji priznaju nesigurnost, a kažnjavaju pouzdani netačni odgovori.

Tehnički razlog iza nastanka halucinacija je činjenica da model uči nad trening podacima koji nisu označeni kao tačni ili netačni. Jedino što on nauči jesu šabloni koji se u podacima javljaju. Stoga, kada treba generisati rezultat, on se generiše tako da odgovara šablonu koji je model naučio, bez obaziranja na validnost i verodostojnost tih informacija. To je upravo proces opisan ranije, gde se naredni token u izlazu bira po njegovoj statističkoj verovatnoći odgovaranja šablonu.

Još jedan problem jeste i pojava koja se naziva overfitting – model izuzetno dobro radi nad trening podacima, ali pri testiranju pokazuje loše rezultate. Model u ovom slučaju neke irelevantne faktore teksta može naučiti kao ključne pri odlučivanju i generisanju izlaznog teksta.

Neki od načina za sprečavanje halucinacija su:
1.	**Korišćenje kvalitetnih trening podataka** – Različiti i dobro struktuirani podaci.
2.	**Selekcija i fine-tuning** – Biramo onaj model koji je specijalizovan za naše potrebe. Treniranje i fine-tuning modela nad specijalizovanim podacima iz određene oblasti.
3.	**Retrieval augmented generation (RAG)** – Informacije se pronalaze iz odabranih baza znanja.
4.	**Prompt inženjering** – Više o njemu kasnije.
5.	**Human in the loop** – Čovek nadgleda i odobrava izlaze iz modela.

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
[contextWindillustracija]: https://github.com/ristovski311/Tutorial_NSI/blob/main/ilustracije/contextWindow.png  

[ibm]:  https://www.ibm.com/think/topics/large-language-models
[microsoftTokens]: https://learn.microsoft.com/en-us/dotnet/ai/conceptual/understanding-tokens
[tokenizerOpenAI]: https://platform.openai.com/tokenizer
[embeddingsIBM]: https://www.ibm.com/think/topics/embedding
[attentionIBM]: https://www.ibm.com/think/topics/attention-mechanism
[contextWindowDataNorth]: https://datanorth.ai/blog/context-length
[contextWindowIBM]: https://www.ibm.com/think/topics/context-window
[temperatureIBM]: https://www.ibm.com/think/topics/llm-temperature
[hallucinationsOpenAI]: https://openai.com/index/why-language-models-hallucinate
[hallucinationsIBM]: https://www.ibm.com/think/topics/ai-hallucinations