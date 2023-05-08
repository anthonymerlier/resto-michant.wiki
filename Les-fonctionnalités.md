- Un `Restaurant` peut avoir plusieurs `Admins` pour gérer les réservations et le menu.
- Une `Reservation` est faite par un `Client` pour une date, une heure et un nombre de personnes données.
- Un `Menu` appartient à un `Restaurant` et possède une description, un sous-titre pour les dispo (creneau) et un prix.
- Un `Dish` appartient à un `Restaurant` et possède une description et un prix.
- Un `Client` peut signaler un `BugReport`.
- Une `Image` peut appartenir à plusieurs `Dishes`.


### Table `Restaurants`

- `id`: clé primaire, auto-increment.
- `name`: chaîne de caractères pour le nom du restaurant.
- `address`: chaîne de caractères pour l'adresse du restaurant.
- `phone_number`: chaîne de caractères pour le numéro de téléphone du restaurant.
- `email`: chaîne de caractères pour l'adresse e-mail du restaurant.
- `hours`: chaîne de caractères pour les horaires d'ouverture du restaurant.
- `max_capacity`: entier pour le nombre maximum de personnes accueillies.

### Table `Admins`

- `id`: clé primaire, auto-increment.
- `restaurant_id`: clé étrangère pour l'id du restaurant lié.
- `username`: chaîne de caractères pour le nom d'utilisateur de l'administrateur.
- `password`: chaîne de caractères pour le mot de passe de l'administrateur.

### Table `Clients`

- `id`: clé primaire, auto-increment.
- `name`: chaîne de caractères pour le nom du client.
- `email`: chaîne de caractères pour l'adresse e-mail du client.
- `password`: chaîne de caractères pour le mot de passe du client.
- `food_allergies`: chaîne de caractères pour les allergies alimentaires du client.

### Table `Reservations`

- `id`: clé primaire, auto-increment.
- `datetime`: datetime pour la date de la réservation.
- `num_people`: entier pour le nombre de personnes dans la réservation.
- `client_id`: clé étrangère pour l'id du client lié.
- `restaurant_id`: clé étrangère pour l'id du restaurant lié.
- `created_at` : date du jour d'ajout de la réservation.
- `updated_at` : date du jour de dernière mise à jour de la réservation.

### Table `Dishes`

- `id`: clé primaire, auto-increment.
- `name`: chaîne de caractères pour le nom du plat.
- `description`: chaîne de caractères pour la description du plat.
- `price`: nombre décimal pour le prix du plat.

### Table `Menus`

- `id`: clé primaire, auto-increment.
- `name`: chaîne de caractères pour le nom du menu.
- `baseline`: chaîne de caractères pour les créneaux de disponibilité du menu.
- `description`: chaîne de caractères pour la description du menu.
- `price`: nombre décimal pour le prix du menu.

### Table `Images`

- `id`: clé primaire, auto-increment.
- `dish_id`: clé étrangère pour l'id de plat lié.
- `file_name`: chaîne de caractères pour l'emplacement de l'image.
- `alt_text`: chaîne de caractères pour le texte alternatif de l'image.

### Table `BugReports`

- `id`: clé primaire, auto-increment.
- `description`: champ texte pour la description du bug.
- `client_id`: clé étrangère pour l'id du client ayant signalé le bug.

---

Ce qui nous donne le tableau suivant : 

| Tables        | Columns        | 
|---------------|-------------------| 
| Restaurants   | - id: Primary key, Auto-increment <br> - name: string <br> - address: string <br> - phone_number: string <br> - email: string <br> - hours: string <br> - max_capacity: integer | 
| Admins        | - id: Primary key, Auto-increment <br> - restaurant_id: Foreign key to Restaurants table <br> - username: string <br> - password: string |
| Clients       | - id: Primary key, Auto-increment <br> - name: string <br> - email: string <br> - password: string <br> - food_allergies: string |
| Reservations  | - id: Primary key, Auto-increment <br> - datetime: datetime <br> - num_people: integer <br> - client_id: Foreign key to Clients table <br> - restaurant_id: Foreign key to Restaurants table <br> - created_at: datetime <br> - updated_at: datetime |
| Dishes        | - id: Primary key, Auto-increment <br> - name: string <br> - description: string <br> - price: decimal |
| Menus         | - id: Primary key, Auto-increment <br> - name: string <br> - baseline: string <br> - description: string <br> - price: decimal |
| Images        | - id: Primary key, Auto-increment <br> - imageable_id: Foreign key (Polymorphic) <br> - imageable_type: string (Polymorphic) <br> - file_name: string <br> - alt_text: string |
| BugReports    | - id: Primary key, Auto-increment <br> - description: text <br> - client_id: Foreign key to Clients table |