# LolloViewer — by Lollo

Visualizzatore locale di immagini per Windows 10/11 x64. La cartella sorgente viene letta senza modificare le immagini. «Salva copia» copia i byte originali nella destinazione; quando un nome è occupato crea `nome (1).jpg`, `nome (2).jpg` e così via.

## Avvio

- **Versione portatile autonoma:** estrai lo ZIP in una cartella e apri `LolloViewer.exe`. Porta con te l'intera cartella; non serve installare .NET.
- **Versione compatta:** estrai lo ZIP in una cartella e apri `LolloViewer.exe`. Richiede **.NET Desktop Runtime 8 x64** sul PC.
- Al primo avvio premi «Apri cartella», poi seleziona la cartella di destinazione al primo «Salva copia». Usa frecce sinistra/destra o i pulsanti. `S` salva una copia. I tasti si cambiano in «Impostazioni».
- Ogni nuova foto viene adattata alla finestra. «100%» mostra i pixel reali; `+`, `−` e «Adatta» regolano la foto corrente.
- «Galleria» mostra le foto in ordine alfabetico in pagine da 60 icone. La dimensione delle icone è configurabile (96, 144, 192, 256 pixel) e resta salvata. Spunta le foto desiderate, oppure premi «Seleziona tutte», poi «Copia selezionate». La selezione resta attiva passando fra pagine.
- La copia salta i duplicati con contenuto identico (SHA-256), anche con nomi diversi. Se il nome coincide ma i contenuti differiscono, usa un suffisso progressivo. Il riepilogo della copia multipla indica copiate, duplicate saltate ed errori.

Impostazioni salvate in `%APPDATA%\LolloViewer\settings.json`. Le distribuzioni condividono le stesse impostazioni per utente. Il programma non ha bisogno di privilegi amministrativi.

## Formati

JPG/JPEG, PNG, BMP, TIFF sono letti dai decoder Windows. WebP usa SkiaSharp incluso nel pacchetto. HEIC/HEIF usa il codec Windows, se installato. Il pulsante «Scarica codec HEIC» apre la [pagina ufficiale HEIF Image Extensions](https://apps.microsoft.com/detail/9pmmsr1cgpwg) nel browser; l'installazione richiede conferma dell'utente. Alcuni HEIC richiedono anche [HEVC Video Extensions](https://apps.microsoft.com/detail/9n4wgh0z6vhq), che può essere a pagamento. Dopo l'installazione, riapri la cartella o riavvia l'app.

## Compilazione dai sorgenti

Requisiti: .NET SDK 8, Windows x64, accesso a NuGet per il primo ripristino di SkiaSharp.

Più semplice: fai doppio clic su **`COMPILA-LOLLOVIEWER.bat`** nella cartella che contiene `source`. Le versioni compilate compariranno in `builds\LolloViewer-compatto` e `builds\LolloViewer-autonomo`. La finestra resta aperta per leggere eventuali errori.

```powershell
cd "source\LolloViewer"
dotnet restore -r win-x64 --source https://api.nuget.org/v3/index.json
dotnet build -c Release --no-restore
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:DebugType=none -o "..\..\builds\LolloViewer-compatto" --source https://api.nuget.org/v3/index.json
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -p:DebugType=none -o "..\..\builds\LolloViewer-autonomo" --source https://api.nuget.org/v3/index.json
```

Le cartelle di distribuzione contengono l'EXE e gli eventuali file di supporto generati da `dotnet publish`; copiale per intero. I sorgenti sono in `source/LolloViewer`. I controlli della logica di copia si eseguono con `dotnet run --project source/LolloViewer.Tests/LolloViewer.Tests.csproj`.

## Limiti verificati

L'app carica un'immagine per volta, ma una foto molto grande richiede comunque memoria per l'immagine decodificata. Il supporto HEIC dipende dai codec installati sul PC. Le immagini corrotte vengono segnalate senza fermare la navigazione.
