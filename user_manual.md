Οδηγίες για Τελικούς Χρήστες

Προαπαιτούμενα
==============

Για να μπορέσετε να εγκαταστήσετε την εφαρμογής *DiavgeiaInsight* είναι απαραίτητα τα εξής :

-   Web Server (Apache, IIS, Nginx)

-   Η γλώσσα προγραμματισμού PHP

-   Σύστημα Διαχερίσης Βάσης Δεδομένων MySQL/MariaDB.

Εφόσον δεν υπάρχει κάποιο από τα παραπάνω, μπορείτε είτε να τα εγκαταστήσετε μεμονομένα, είτε να κατεβάσετε ένα από τα \*AMP πακέτα που κυκλοφορούν, όπως το XAMPP (<https://www.apachefriends.org/index.html>) ή το WAMP (https://bitnami.com/).

### Ρυθμίσεις PHP

Επειδή κάποιες από τις εργασίες που γίνονται στην εφαρμογή, όπως η ενημέρωση των αποφάσεων από τη Διαύγεια, είναι χρονοβόρες, θα χρειαστεί να τροποποιήσουμε δύο (2) παραμέτρους στο αρχείο ρυθμίσεων της PHP (php.ini).

-   max\_execution\_time : Προτίνεται ο ορισμός μιας αρκετά μεγάλης τιμής (\>600sec).

-   memory\_limit : Χρειάζεται να οριστεί σε τιμή \>1024Μ.

Οι τιμές αυτές είναι μόνο για την περίπτωση της αρχικής ενημέρωσης μέσω του API της Διαύγειας, μπορείτε δηλαδή να τις επαναφέρετε στην αρχική τους κατάσταση.

**ΠΡΟΣΟΧΗ :** Μετά την τροποποίηση και για να περαστεί η αλλαγή στο σύστημα, θα πρέπει να επανεκκινήσετε τον Web Server.

Εγκατάσταση
===========

Το αρχείο εγκατάστασης μπορείτε να το βρείτε στο repository του Github (<https://github.com/ellak-monades-aristeias/DiavgeiaInsights>), πατώντας στην επιλογή '*Download ZIP*'.

Στα βασικά του περιεχόμενα είναι οι εξής κατάλογοι :

-   **basic** : Περιέχει τα PHP αρχεία για το Web Server.

-   **PE1\_DB** : Περιέχει τα SQL με τον σκελετό και δοκιμαστικά δεδομένα για να λειτουργήσει η εφαρμογή.

-   **PE4\_Manuals** : Περιέχει ενημερωμένες οδηγίες χρήσης και υλικό παρουσίασης.

### Web αρχεία

Τοποθετείστε τον κατάλογο **basic** στο root κατάλογο του Web Server (π.χ. htdocs).

### Βάση Δεδομένων

Από τον κατάλογο **PE1\_DB**, χρησιμοποιούμε το αρχείο diavgeiainsights.sql (<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE1_DB/diavgeiainsights.sql>) για να εισάγετε το σχήμα της βάσης δεδομένων μαζί με κάποια βασικά δεδομένα.

Η εισαγωγή μπορεί να γίνει μέσω γραμμής εντολών, ή πρόγράμματος όπως το MySQL Workbench και το phpMyAdmin.

Τέλος στο αρχείο basic/config/db.php πρέπει να εισάγετε τα σωστά στοιχεία σύνδεσης.

\<?php

return [

'class' =\> 'yii\\db\\Connection',

'dsn' =\> 'mysql:host=localhost;dbname=diavgeiainsights',

'username' =\> 'USERNAME',

'password' =\> 'PASSWORD',

'charset' =\> 'utf8',

];

Πλοήγηση
========

Μετά την επιτυχημένη εγκατάσταση μπορείτε να πλοηγηθείτε στην εφαρμογή χρησιμοποιώντας τον φυλλομετρητή σας (browser).

Αν π.χ. το root directory δείχνει στο [http://localhost](<http://localhost/>), τότε η εφαρμογή μας θα βρίσκεται στο <http://localhost/basic/web> .

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/00_homepage.jpg?raw=true>)

Η αρχική οθόνη της εφαμοργής μας.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/02_login.jpg?raw=true>)

Από το μενού Login, μπορούμε να κάνουμε είσοδο στο σύστημα και να έχουμε περισσότερες επιλογές. Ο default χρήστης και κωδικός είναι ο admin/admin.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/03_organisations.jpg?raw=true>)

Η σελίδα με τους διαθέσιμους Οργανισμούς

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/08_about.jpg?raw=true>)

Η σελίδα με τα Σχετικά του προγράμματος.

### [media/image5.jpg](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/05_admin_panel02.jpg?raw=true>)

Πίνακας Ελέγχου – Διαχείριση

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/04_admin_panel01.jpg?raw=true>)

Στον πίνακα ελέγχου, μπορείτε να ορίσετε τους Οργανισμούς που θέλετε να κατεβάσετε στοιχεία, τον τύπο των αποφάσεων (υποστηρίζεται μόνο Β.2.1), καθώς και το εύρος ημερομηνιών (από-έως).

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/05_admin_panel02.jpg?raw=true>)

Πατώντας στο dropdown στοιχείο με τους οργανισμούς, εμφανίζεται η λίστα με τους επιλεγμένους και διαθέσιμους οργανισμούς (\~4200), ενώ υποστηρίζεται και η λειτουργία αναζήτησης.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/06_admin_panel03.jpg?raw=true>)

Πατώντας πάνω σε μια από τις ημερομηνίες, εμφανίζεται το κουτάκι με το ημερολόγιο για πιο εύκολη και κατανοητή είσοδο της ημερομηνίας.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/07_admin_panel04.jpg?raw=true>)

Αφού έχετε ολοκληρώσει με τη διαδικασία αυτή, πατώντας το πλήκτρο 'Ανανέωση', αποθηκεύονται οι ρυθμίσεις σας στη ΒΔ.

Στο δεξί μέρος της οθόνης, στο πατώντας το πλήκτρο 'Ενημέρωση Από τη Διαύγεια', τρέχει στο παρασκήνιο η διαδικασία ενημέρωσης της ΒΔ από τη Διαύγεια. Η διαδικασία μπορεί να είναι χρονοβόρος, ενώ όσο τρέχει εμφανίζεται στην οθόνη μας το εικονίδιο του 'loading'

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/07_admin_panel04.jpg?raw=true>)

### Αναζήτηση Αποφάσεων και Αποτελεσμάτων

Στο μενού 'Αναζήτηση' εμφανίζεται η βασική οθόνη αναζήτησης αποφάσεων και στατιστικών. Τα ερωτήματα είναι “προκατασκευασμένα” και οι παράμετροι αναζήτησης δίνονται από τα πεδία.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/09_resultmain.jpg?raw=true>)

Α. Αποφάσεις ανά μήνα για Οργανισμό.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/10_org_month_01.jpg?raw=true>)

Το πρώτο ερώτημα, θέλει σαν παράμετρο έναν από τους οργανισμούς τα στοιχεία των οποίων έχετε ήδη αποθηκεύσει στη Βάση Δεδομένων.

Πατώντας στο πλήκτρο 'Εμφάνιση' περνάμε στη σελίδα αποτελεσμάτων.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/10_org_month_02.jpg?raw=true>)

Η οθόνη αποτελεσμάτων αποτελείται από ένα διάγραμμα όπου εμφανίζονται τα ποσά των αποφάσεων τύπου Β.2.1 (Έγκριση Πληρωμής) ανά μήνα.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/10_org_month_03.jpg?raw=true>)

Επίσης έχουμε και τον πίνακα αποτελεσμάτων όπου έχουμε περισσότερα στοιχεία συνολικό ΠΟΣΟ, ΠΛΗΘΟΣ αποφάσεων και Μέσος Όρος (ΜΟ).

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/10_org_month_04.jpg?raw=true>)

Παράλληλα στον πίνακα έχουμε και την επιλογή εμφάνισης όλων των αποτελεσμάτων ή την σελιδοποίησή τους με το πλήκτρο 'Page/All'.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/10_org_month_04.jpg?raw=true>)

Επιπλέον, υπάρχει και η επιλογή εξαγωγής των αποτελεσμάων σε HTML μορφή, σε CSV αρχείο, απλό κείμενο, φύλλο Excel, PDF και JSON, για περαιτέρω επεξεργασία.

Β. Αποφάσεις ανά CPV για Οργανισμό

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/11_org_cpv_01.jpg?raw=true)

Το δεύτερο ερώτημα, θέλει σαν παράμετρο έναν από τους οργανισμούς τα στοιχεία των οποίων έχετε ήδη αποθηκεύσει στη Βάση Δεδομένων.

Πατώντας στο πλήκτρο 'Εμφάνιση' περνάμε στη σελίδα αποτελεσμάτων.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/11_org_cpv_02.jpg?raw=true>)

Η οθόνη αποτελεσμάτων αποτελείται από ένα διάγραμμα όπου εμφανίζονται τα ποσά των αποφάσεων τύπου Β.2.1 (Έγκριση Πληρωμής) ανά CPV (Common Procurement Vocabulary).

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/11_org_cpv_03.jpg?raw=true>)

Τέλος έχουμε τον πίνακα αποτελεσμάτων όπου έχουμε περισσότερα στοιχεία όπως συνολικό ΠΟΣΟ, ΠΛΗΘΟΣ αποφάσεων και Μέσος Όρος (ΜΟ).

Γ. Αποφάσεις ανά Μήνα για CPV και Οργανισμό

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/12_org_cpv_month_01.jpg?raw=true>)

Σε αυτό το ερώτημα θα χρειαστούμε πέρα από τον οργανισμό και το CPV που θέλουμε να αναζητήσουμε.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/12_org_cpv_month_02.jpg?raw=true>)

Η οθόνη αποτελεσμάτων αποτελείται από ένα διάγραμμα όπου εμφανίζονται τα ποσά των αποφάσεων τύπου Β.2.1 (Έγκριση Πληρωμής) ανά μήνα για το συγκεκριμένο CPV και οργανισμό.

![](<https://github.com/ellak-monades-aristeias/DiavgeiaInsights/blob/master/PE4_Manuals/usermanual/12_org_cpv_month_03.jpg?raw=true>)

Καθώς και τον πίνακα αποτελεσμάτων όπου έχουμε περισσότερα στοιχεία όπως συνολικό ΠΟΣΟ, ΠΛΗΘΟΣ αποφάσεων και Μέσος Όρος (ΜΟ).
