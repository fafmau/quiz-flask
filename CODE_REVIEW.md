# Code Review: quiz-flask

## Points critiques

1. **Hachage de mot de passe insuffisant**  
   `hash_password` applique un simple SHA-256 sans sel, ce qui laisse les mots de passe vulnérables aux attaques par dictionnaire et rainbow tables. Il est recommandé d'utiliser `werkzeug.security.generate_password_hash` (PBKDF2) ou `argon2-cffi` pour un hachage fort et salé, et `check_password_hash` lors de la vérification.【F:main.py†L43-L55】【F:main.py†L176-L186】

2. **Gestion des curseurs MySQL incomplète**  
   Plusieurs fonctions ouvrent un curseur sans le fermer (par ex. `get_user_by_pseudo`), ce qui peut mener à des fuites de ressources et dépasser la limite de connexions. L'utilisation d'un gestionnaire de contexte (`with mysql.connection.cursor() as cur:`) ou un `try/finally` assurerait la fermeture systématique des curseurs.【F:main.py†L46-L55】【F:main.py†L125-L161】

3. **Recalcul répétitif des questions**  
   `load_questions()` relit et mélange le fichier à chaque appel. Des routes comme `/start_quiz`, `/next_question` ou même la page d'accueil y font appel, ce qui crée des accès disque fréquents et rend la pagination incohérente (un même utilisateur peut obtenir des ordres de réponses différents entre deux requêtes). Mettre en cache le résultat et mémoriser l'indice correct avant le mélange éviterait ces coûts et garantirait la cohérence des sessions.【F:main.py†L59-L78】【F:main.py†L194-L279】

4. **Calcul du classement peu efficace**  
   `get_leaderboard` exécute une requête supplémentaire par utilisateur pour compter les réponses, entraînant un pattern N+1. Un calcul SQL unique avec `JOIN` et agrégation réduirait la charge sur la base de données et améliorerait la latence de la page d'accueil.【F:main.py†L98-L118】【F:main.py†L125-L161】

5. **Gestion de configuration sensible**  
   L'application tombe en mode "dev" (secret key et identifiants MySQL par défaut) si les variables d'environnement ne sont pas définies, augmentant les risques en production. Il serait préférable de lever une erreur ou de journaliser un avertissement critique quand ces variables manquent, pour éviter de lancer l'app avec des valeurs faibles.【F:main.py†L11-L35】

## Améliorations recommandées

- Remplacer le hachage maison par `generate_password_hash` / `check_password_hash` et migrer les mots de passe existants avec un script.
- Centraliser la gestion des curseurs avec un helper context manager (`with mysql.connection.cursor() as cur:`) et fermer systématiquement après usage.
- Mettre en place un cache mémoire (ex. `functools.lru_cache` ou stockage en base) pour les questions afin d'éviter les relectures, ou charger le fichier au démarrage et ne mélanger que lors de la sélection du bloc pour un utilisateur.
- Réécrire `get_leaderboard` avec une requête agrégée (`LEFT JOIN user_questions` + `COUNT(*)` + `SUM`) pour calculer score et total en une seule fois.
- Valider la configuration au démarrage (ex. lever une `RuntimeError` si `SECRET_KEY` ou `MYSQL_PASSWORD` est absent en production) et documenter clairement les variables nécessaires.

