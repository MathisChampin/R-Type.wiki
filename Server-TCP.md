# Documentation Technique : Serveur TCP de Lobby

## Introduction
Le serveur TCP de lobby gère les connexions client, la création et la gestion des lobbys, ainsi que la communication entre les joueurs. Ce document fournit une explication détaillée des fonctionnalités implémentées dans la classe `LobbyServerTCP`.

---

## Structure et Fonctionnalités

### Classe `LobbyServerTCP`
La classe `LobbyServerTCP` gère les opérations suivantes :
- Acceptation des connexions TCP.
- Gestion des lobbys (création, suppression, mise à jour).
- Communication et traitement des commandes des clients.

### Membres Principaux
- `acceptor_` : Gère les connexions entrantes.
- `lobbies_` : Carte contenant les informations sur chaque lobby.
- `clientPlayerIds_` : Associe chaque socket à un identifiant de joueur unique.
- `playerIdCounter_` : Compteur pour générer des identifiants uniques pour les joueurs.
- `lobbies_mutex_` : Protège l'accès concurrentiel aux lobbys.

---

## Fonctionnalités Détaillées

### 1. Gestion des Connexions
**Acceptation des connexions TCP :**
- Utilise `asio::ip::tcp::acceptor` pour écouter les connexions entrantes.
- Chaque client connecté reçoit un identifiant unique (`playerId`).

**Code Principal :**
```cpp
void LobbyServerTCP::acceptConnection() {
    auto socket = std::make_shared<asio::ip::tcp::socket>(acceptor_.get_executor());
    acceptor_.async_accept(*socket, [this, socket](std::error_code ec) {
        if (!ec) {
            auto remoteEndpoint = socket->remote_endpoint();
            auto clientIP = remoteEndpoint.address().to_string();
            auto clientPort = remoteEndpoint.port();
            std::cout << "New client connected from IP: " << clientIP << " on port: " << clientPort << std::endl;
            handleClient(socket, clientIP);
        }
        acceptConnection();
    });
}
```

### 2. Gestion des Lobbys

#### Création de Lobby
- Les joueurs peuvent créer des lobbys via la commande `CREATE_LOBBY <lobbyId>`.
- Chaque lobby est identifié par un `lobbyId` unique.

**Code Principal :**
```cpp
std::string LobbyServerTCP::createLobby(const std::string& lobbyId, const std::string& creatorIP) {
    std::lock_guard<std::mutex> lock(lobbies_mutex_);
    if (lobbies_.find(lobbyId) != lobbies_.end()) {
        return "ERROR: Lobby already exists.\n";
    }
    lobbies_[lobbyId] = Lobby{lobbyId, {}, {}, creatorIP};
    return "Lobby created with ID: " + lobbyId + "\n";
}
```

#### Liste des Lobbys
- Renvoie tous les lobbys actifs et leur nombre de joueurs via la commande `LIST_LOBBIES`.

#### Joindre un Lobby
- Les joueurs peuvent rejoindre un lobby existant avec la commande `JOIN_LOBBY <lobbyId>`.

**Code Principal :**
```cpp
std::string LobbyServerTCP::joinLobby(const std::string& lobbyId, const std::string& playerId) {
    std::lock_guard<std::mutex> lock(lobbies_mutex_);
    if (lobbies_.find(lobbyId) == lobbies_.end()) {
        return "ERROR: Lobby does not exist.\n";
    }
    lobbies_[lobbyId].players.push_back(playerId);
    return "Player " + playerId + " joined lobby " + lobbyId + "\n";
}
```

#### Quitter un Lobby
- Les joueurs quittent leur lobby avec la commande `LEAVE_LOBBY`. Si le lobby devient vide, il est supprimé.

---

### 3. Communication Client-Serveur

#### Commandes Supportées
- **`LIST_LOBBIES`** : Renvoie la liste des lobbys disponibles.
- **`CREATE_LOBBY <lobbyId>`** : Crée un nouveau lobby.
- **`JOIN_LOBBY <lobbyId>`** : Permet à un joueur de rejoindre un lobby existant.
- **`LEAVE_LOBBY`** : Permet à un joueur de quitter son lobby.
- **`SEND_MESSAGE <message>`** : Envoie un message à tous les joueurs du lobby.
- **`GET_CHAT_HISTORY`** : Renvoie l'historique des messages du lobby.

#### Traitement des Requêtes
Les requêtes sont traitées par la fonction `processRequest`, qui utilise un parseur basé sur des commandes textuelles.

**Code Principal :**
```cpp
std::string LobbyServerTCP::processRequest(const std::string& request, const std::string& playerId, const std::string& clientIP) {
    std::stringstream sstream(request);
    std::string command;
    sstream >> command;

    if (command == "LIST_LOBBIES") {
        return listLobbies();
    } else if (command == "CREATE_LOBBY") {
        std::string lobbyId;
        sstream >> lobbyId;
        return createLobby(lobbyId, clientIP);
    } else if (command == "JOIN_LOBBY") {
        std::string lobbyId;
        sstream >> lobbyId;
        return joinLobby(lobbyId, playerId);
    }
    return "ERROR: Unknown command\n";
}
```

---

## Points Clés de la Conception

### Gestion des Concurrences
- **Mutex** : Protège les structures partagées (`lobbies_`).

### Robustesse du Serveur
- Traitement des erreurs pour éviter les crashs.
- Gestion des déconnexions client grâce à la détection EOF.

---

## Améliorations Futures
- Support des statistiques de lobbys (temps moyen dans un lobby, etc.).
- Ajout de logs plus détaillés pour le débogage.
- Migration vers un système de gestion d'événements réactifs.

---

## Conclusion
Ce serveur TCP constitue le cœur de la gestion des lobbys pour le jeu **R-Type**. Il fournit une architecture robuste, extensible et bien conçue pour gérer efficacement les interactions des joueurs.

