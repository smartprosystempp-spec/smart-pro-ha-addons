# Changelog

## 0.14.4 — Session does not stop on a short server error
- If the Smart Pro server answers with a short error during a session (server error or overload), the session keeps running and tries again, within the same 30-second limit as for network drops.
- When the session does stop for this reason, the log now shows the server's code and reason.

## 0.14.3 — Clear message when the service is unreachable
- If Smart Pro does not answer properly (maintenance, site protection, server error), the customer sees «Η υπηρεσία Smart Pro δεν είναι διαθέσιμη αυτή τη στιγμή. Δοκιμάστε ξανά σε λίγα λεπτά.» instead of «μη αναμενόμενη απάντηση».

## 0.14.2 — One copy of the app
- The app now lives only in the folder `smart-pro-remote-support-session/`. The second copy at the top of the repository was removed, so Home Assistant always sees the same version.
- No change in function.

## 0.14.1 — Same look as Smart Pro System
- Header like Smart Pro System and Managed Support: SP mark, title, version, «← Εφαρμογές».
- Page body in one frame with the same colours, notices and buttons.
- Display only. Session flow, code check, timing, messages, temporary Home Assistant account and the session script (phase-f 0.14.0) unchanged.

## 0.14.0 — Release 2 (πελάτης): συμπαγείς οθόνες, καθαρότερα κείμενα
- Όλες οι οθόνες μικρότερες: χωράνε σε τάμπλετ και κινητό χωρίς κύλιση. Ο «τεχνικός συνδέθηκε» και ο χρόνος που απομένει είναι δίπλα-δίπλα.
- Ο χρόνος που απομένει δείχνει 30 λεπτά (όχι 31): δεν μετράει το 1 λεπτό εκκίνησης. Η ώρα λήξης («λήγει στις ΩΩ:ΛΛ») μένει η ίδια με το Admin.
- Η δημιουργία προσωρινού λογαριασμού εμφανίζεται ως «ΠΡΟΑΙΡΕΤΙΚΟ», με κοντό κείμενο.
- Το «Γράψτε στον τεχνικό» είναι πλέον κουμπί, και φαίνονται τα 4 τελευταία μηνύματα.
- Ο execution core έγινε `phase-f-ui-0.14.0.sh` (μόνο version marker, χωρίς αλλαγή λειτουργίας).

## 0.13.0 — Κωδικοί διαχειριστή, μηνύματα, ασφαλές κλείσιμο

- Δέχεται κωδικούς διαχειριστή με διάρκεια 5–240 λεπτά (πριν μόνο 30/60/90). Ο έλεγχος διάρκειας γίνεται και στο UI και στον execution core (`phase-f-ui-0.13.0.sh`).
- Η οθόνη του πελάτη δείχνει «Ο τεχνικός έχει συνδεθεί», την ώρα λήξης («Λήγει στις ΩΩ:ΛΛ», με τη ζώνη ώρας του Home Assistant) και τα μηνύματα. Ο πελάτης μπορεί να γράψει στον τεχνικό (ξεχωριστή σελίδα, χωρίς αυτόματη ανανέωση, ώστε να μη χάνεται το κείμενο).
- Ενδιάμεση ένδειξη «Ολοκληρώνεται το κλείσιμο» όταν τελειώσει ο χρόνος.
- Η αναφορά τέλους προς τον Broker δοκιμάζεται ξανά για ~4 λεπτά. Αν αποτύχει, η συνεδρία δεν εμφανίζεται ως αποτυχημένη· ο Broker την κλείνει μόνος του.
- Αν χαθεί η επικοινωνία λίγο πριν το τέλος του χρόνου, θεωρείται κανονική ολοκλήρωση.
- Η διαγραφή του προσωρινού λογαριασμού δοκιμάζεται ξανά για ~5 λεπτά (πριν ~15 δευτερόλεπτα).
- `boot: auto`: το add-on ξεκινά μόνο του μετά από επανεκκίνηση. Χωρίς να έχει πατηθεί κάτι από τον πελάτη, δεν γίνεται καμία σύνδεση.
- Dockerfile: προστέθηκε `tzdata`.

## 0.12.0 — Αυτόματη πρόσβαση τεχνικού στο Home Assistant (τοπικός proxy)

- Νέο αρχείο `ha_proxy.py`: μικρός τοπικός proxy (127.0.0.1:80 μέσα στο add-on → Home Assistant). Ξεκινά ΜΟΝΟ όταν ο πελάτης πατήσει «Δημιουργία προσωρινού λογαριασμού» και σταματά πριν διαγραφεί ο λογαριασμός, στο τέλος της συνεδρίας (ή στον τερματισμό του add-on). Αν δεν ξεκινήσει, δεν δημιουργείται λογαριασμός.
- Keep-alive: οι συνδέσεις μένουν ανοιχτές μετά από κάθε απάντηση. Αυτό ήταν η αιτία που το dashboard του Home Assistant δεν συνδεόταν μέσω relay (το πρώτο μήνυμα ταυτοποίησης του browser χανόταν όταν ο relay έπρεπε να ανοίξει νέο tunnel).
- Αφαιρεί headers `X-Forwarded-*`/`Forwarded`/`Via`/`X-Real-IP` (το Home Assistant τα απορρίπτει με 400 όταν δεν έχει ρυθμιστεί reverse proxy) και `Sec-WebSocket-Extensions`.
- Εύρεση Home Assistant αυτόματα: δοκιμάζει 172.30.32.1:80, homeassistant:80, homeassistant:8123, 172.30.32.1:8123.
- Streaming για μεγάλες/ατέλειωτες απαντήσεις, chunked request bodies, HEAD/204/304, WebSocket με απευθείας μεταφορά.
- Καταγράφει μόνο έναρξη/λήξη και αριθμούς αιτημάτων. Δεν καταγράφει διαδρομές, headers, cookies ή περιεχόμενο.
- Ακούει μόνο στο loopback του container. Δεν αλλάζει τίποτα στον execution core (`phase-f-ui-0.12.0.sh`: μόνο version marker).
- Δοκιμές: 23 έλεγχοι proxy με ψεύτικο Home Assistant (keep-alive, headers, WebSocket, streaming, σφάλματα) και 11 έλεγχοι κύκλου ζωής.

## 0.11.0 — Προαιρετικός προσωρινός λογαριασμός Home Assistant για τον τεχνικό

- Στην οθόνη «σύνδεση ενεργή» εμφανίζεται κουμπί «Δημιουργία προσωρινού λογαριασμού» με σαφή εξήγηση. Τίποτα δεν δημιουργείται χωρίς το πάτημά του.
- Δημιουργείται ένας λογαριασμός διαχειριστή (μόνο τοπική σύνδεση), στέλνεται κρυπτογραφημένος στο Broker και διαγράφεται αυτόματα όταν τελειώσει η συνεδρία. Αν η αποστολή αποτύχει, ο λογαριασμός διαγράφεται αμέσως.
- Δεύτερη ασφάλεια: καθαρισμός υπολοίπων στην εκκίνηση και στον τερματισμό του add-on.
- config.yaml: νέα άδεια homeassistant_api. Dockerfile: openssl. Νέο αρχείο ha_account.py.
- Execution core (phase-f-ui-0.11.0.sh): μόνο version marker + αρχείο context για τον λογαριασμό. Χωρίς αλλαγή σε validation, watch/revoke, παράταση ή cleanup.

## 0.10.0 — Παράταση χωρίς έγκριση: ενημέρωση πελάτη & σαφέστερα κείμενα

- Όταν ο τεχνικός προσθέτει χρόνο, η οθόνη του πελάτη δείχνει «Ο τεχνικός πρόσθεσε N λεπτά στη συνεδρία» (αθροιστικά).
- Το «Χρόνος υποστήριξης: Απομένουν…» γίνεται «Χρόνος που απομένει: Υπολείπονται περίπου N λεπτά».
- Αφαιρέθηκε η αναφορά σε έγκριση παράτασης από το email.
- Execution core (phase-f-ui-0.10.0.sh): μόνο version marker. Χωρίς αλλαγή σε validation, authorization, watch/revoke ή cleanup.

## 0.9.9 — Active connection indicator & time left

- Μόλις ξεκινήσει η σύνδεση, η οθόνη γίνεται πράσινη: «Η σύνδεση είναι ενεργή. Ο τεχνικός μπορεί να συνδεθεί τώρα.» (αντί για μόνιμο κίτρινο «σε εξέλιξη»).
- Εμφανίζεται εκτίμηση χρόνου που απομένει («Απομένουν περίπου N λεπτά»), υπολογισμένη από το υπάρχον runtime όριο· περιλαμβάνει εγκεκριμένη παράταση.
- Μήνυμα ότι ο τεχνικός μπορεί να προτείνει παράταση που εγκρίνεται από τον σύνδεσμο του email.
- Το execution core (phase-f-ui-0.9.9.sh) αλλάζει μόνο στο version marker. Χωρίς αλλαγή σε validation, authorization, παράταση, watch/revoke ή cleanup.

## 0.9.8 — Customer wording & clearer two-step screens

- Οι οθόνες δείχνουν «Βήμα 1 από 2» (κωδικός) και «Βήμα 2 από 2» (πάτημα «Έναρξη ασφαλούς σύνδεσης»). Το προειδοποιητικό πλαίσιο στο βήμα 2 λέει καθαρά ότι η σύνδεση δεν έχει ξεκινήσει.
- Η διάρκεια εμφανίζεται ουδέτερα (όχι πράσινο «έτοιμο») και λέει ότι μετράει από το πάτημα «Έναρξη ασφαλούς σύνδεσης».
- Αφαιρέθηκαν όροι όπως HTTPS, logs, Διαμόρφωση, agent, runtime, Phase F, Broker/watchdog, fail-closed από κείμενα προς τον πελάτη.
- Νέα περιγραφή στην κάρτα του Home Assistant.
- Το execution core (phase-f-ui-0.9.8.sh) αλλάζει μόνο στο version marker. Χωρίς αλλαγή σε validation, authorization, διάρκεια, παράταση, watch/revoke ή cleanup.

## 0.9.7 — Presentation & Documentation Polish

- Καθαρό customer-facing κείμενο στην κάρτα του Home Assistant.
- Νέα ελληνική τεκμηρίωση με τη ροή κωδικός → επιβεβαίωση → ρητή έναρξη σύνδεσης.
- Το Ingress footer γίνεται `Smart Pro System · Προσωρινή Υποστήριξη` αντί για engineering runtime label.
- Διευκρινίζεται ότι ο προσωρινός κωδικός δημιουργείται από τον ασφαλή σύνδεσμο της συνεδρίας.
- Η Διαμόρφωση εξηγεί ότι το Broker endpoint είναι προρυθμισμένο και δεν αλλάζει στην κανονική χρήση.
- Το execution core παραμένει λειτουργικά ίδιο με την επαληθευμένη 0.9.6. Το νέο `phase-f-ui-0.9.7.sh` είναι η ίδια ροή με αλλαγή μόνο του version marker.
- Δεν αλλάζουν code validation, Phase E/F authorization, duration contract, extension consent, watch/revoke, MeshAgent foreground execution ή cleanup.

## 0.9.6 — Ingress Active-State Restoration

- Επαναφορά της ενεργής in-memory οθόνης συνεδρίας μετά από refresh/re-open του Ingress.
- Χωρίς επαναφορά κωδικού, δεύτερο validation, νέα authorization ή δεύτερο MeshAgent process.
