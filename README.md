# PoC 2 : Domptez DeepSeek R1 avec un "Gardien" .NET

Bienvenue dans le Labo **Hybrid CodeFlow AI**.

Ce PoC démontre comment utiliser la puissance des nouveaux modèles de raisonnement (Reasoning Models) comme **DeepSeek R1** dans vos automatisations, sans casser vos workflows N8N à cause de formats de sortie instables.

### 1. Le Problème : Le Génie Incontrôlable

DeepSeek R1 est incroyable pour le raisonnement complexe. Cependant, contrairement aux modèles classiques, il "réfléchit" avant de répondre. Cela se traduit par une sortie verbeuse qui inclut souvent ses pensées internes :

```xml
<think>
L'utilisateur demande d'extraire une facture.
Je dois vérifier le montant... C'est 500 euros.
Le format demandé est JSON.
</think>
Si vous connectez directement cette réponse à un nœud N8N qui attend un JSON strict, le workflow plante (JSON Parse Error). De plus, le modèle ajoute souvent des blocs Markdown (```json ... ```) qui nécessitent un nettoyage manuel.

2. La Solution Hybride : Le "Schema Enforcer" .NET
Le No-Code (N8N) n'est pas conçu pour effectuer des nettoyages de texte complexes (Regex avancées) de manière performante et maintenable. C'est le rôle du Code (.NET).

Nous plaçons une API .NET intermédiaire qui agit comme un filtre sanitaire :

N8N envoie la consigne (Prompt) à notre API .NET.

.NET appelle DeepSeek R1.

.NET nettoie la réponse (suppression des balises <think>, nettoyage du Markdown).

.NET valide que le résultat est bien un JSON valide.

N8N reçoit uniquement le JSON propre et exploitable.

3. La Stack Technique
Orchestrateur : N8N (v1.x)

Gardien : .NET 8 (Minimal API)

IA : DeepSeek R1 (via une API rapide comme Groq, OpenRouter ou Ollama localement).

4. Les Actifs (Code Source)
Partie A : Le Gardien (.NET Minimal API)
Créez le projet :

Bash

dotnet new webapi -minimal -n DeepSeekGuard
dotnet user-secrets init
# Remplacez par votre clé API (Groq ou autre)
dotnet user-secrets set "DeepSeek:ApiKey" "gsk_..."
Le Code (Program.cs) :

C#

using System.Text.RegularExpressions;
using System.Text.Json;
using System.Net.Http.Headers;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHttpClient();

// Récupération sécurisée de la clé
var apiKey = builder.Configuration["DeepSeek:ApiKey"];

var app = builder.Build();

app.MapPost("/api/ask-r1", async (PromptRequest request, IHttpClientFactory clientFactory) =>
{
    // 1. Validation de l'entrée
    if (string.IsNullOrWhiteSpace(request.Prompt)) 
        return Results.BadRequest("Le prompt est vide.");

    var client = clientFactory.CreateClient();
    
    // 2. Configuration de la requête vers le fournisseur IA (ici Groq pour l'exemple)
    // Note : DeepSeek R1 est disponible via plusieurs providers.
    var requestBody = new
    {
        model = "deepseek-r1-distill-llama-70b", 
        messages = new[] { 
            new { role = "system", content = "Tu es un expert en extraction de données. Tu dois répondre UNIQUEMENT avec un objet JSON valide. Pas de texte avant ou après." },
            new { role = "user", content = request.Prompt } 
        },
        temperature = 0.6
    };

    // 3. Appel API
    client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiKey);
    var response = await client.PostAsJsonAsync("[https://api.groq.com/openai/v1/chat/completions](https://api.groq.com/openai/v1/chat/completions)", requestBody);
    
    if (!response.IsSuccessStatusCode) 
        return Results.Problem($"Erreur Provider IA: {response.StatusCode}");

    var jsonResponse = await response.Content.ReadFromJsonAsync<JsonElement>();
    
    // Extraction du contenu brut (qui contient souvent les balises <think>)
    // Note : Adaptez le parsing selon la structure de réponse de votre provider
    var rawContent = jsonResponse.GetProperty("choices")[0].GetProperty("message").GetProperty("content").GetString();

    if (string.IsNullOrEmpty(rawContent)) return Results.Problem("L'IA a renvoyé une réponse vide.");

    // ---------------------------------------------------------
    // 4. LA MAGIE HYBRIDE : Nettoyage (Sanitization)
    // ---------------------------------------------------------

    // Étape A : Supprimer le processus de pensée (<think>...</think>)
    var cleanContent = Regex.Replace(rawContent, @"<think>.*?</think>", "", RegexOptions.Singleline).Trim();

    // Étape B : Supprimer les blocs de code Markdown (```json ... ```)
    cleanContent = cleanContent.Replace("```json", "").Replace("```", "").Trim();

    // ---------------------------------------------------------
    // 5. Validation du Schéma (Schema Enforcement)
    // ---------------------------------------------------------
    try 
    {
        // On tente de parser le résultat en JSON. 
        // Si l'IA a échoué, cela lèvera une exception ICI, protégeant N8N.
        var jsonObject = JsonDocument.Parse(cleanContent);
        
        // Si succès, on retourne le JSON propre avec le bon Content-Type
        return Results.Content(cleanContent, "application/json");
    }
    catch (JsonException)
    {
        // Gestion d'erreur robuste : on explique pourquoi ça a échoué
        return Results.Problem("L'IA a généré un contenu qui n'est pas du JSON valide malgré le nettoyage.");
    }
});

app.Run();

// Contrat de données simple pour N8N
record PromptRequest(string Prompt);
Partie B : L'Orchestrateur (Workflow N8N)
Configuration du nœud HTTP Request pour appeler notre Gardien.

Method : POST

URL : http://host.docker.internal:5000/api/ask-r1 (ou localhost)

Body Content Type : JSON

Body Parameters :

Prompt : (Exemple) "Extrais les entités nommées du texte suivant : 'Apple a racheté la startup AI-Gen pour 200 millions de dollars à San Francisco.' Réponds en JSON avec les clés : Organisation, Montant, Ville."

5. Conclusion : Pourquoi cette architecture ?
Ce PoC prouve que pour utiliser des IA avancées en production, l'approche hybride est supérieure :

Stabilité : N8N ne reçoit jamais de déchets (<think> tags). Il ne reçoit que du JSON valide ou une erreur standardisée HTTP 500.

Flexibilité : Vous pouvez changer de modèle (passer de DeepSeek à Llama 3 ou GPT-4) en modifiant uniquement le code .NET, sans toucher à vos workflows N8N.

Rejoignez la discussion !

Vous voulez voir d'autres cas d'usage Hybrides ? Rejoignez notre communauté d'experts "Hybrid CodeFlow AI" sur Discord.