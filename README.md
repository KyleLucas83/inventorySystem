# Inventaire — application locale hors ligne

L’application se lance en ouvrant `index.html` dans un navigateur de bureau. Elle ne charge aucune bibliothèque distante et ne fait aucun appel réseau. Les données sont stockées dans IndexedDB, dans le profil du navigateur.

## Sauvegarde JSON automatique

1. Ouvrir `index.html` dans un navigateur qui prend en charge l’API File System Access (par exemple une version récente de Chrome ou Edge).
2. Cliquer sur **Choisir le fichier de sauvegarde…** et choisir/créer `Inventaire.json`.
3. Les modifications de texte et les références de photos seront ensuite écrites dans ce même fichier. Le navigateur peut redemander une autorisation après redémarrage ou révocation de permission; cliquez alors de nouveau sur le bouton de sauvegarde.
4. Si le navigateur ne prend pas en charge cette API, l’application reste utilisable, mais la sauvegarde nécessite un téléchargement manuel.

Le JSON principal contient les données de l’inventaire et les identifiants des photos, pas les octets des photos. Les photos sont des Blob binaires indépendants dans un magasin IndexedDB et sont optimisées en WebP lorsque le navigateur le permet. Elles ne sont donc pas incluses dans ce fichier et ne peuvent pas être restaurées depuis ce JSON seul. Utilisez **Télécharger la sauvegarde sans photos** pour obtenir une copie texte portable, sans références d’images. Gardez une copie du fichier JSON et sachez que les photos restent liées au profil de navigateur utilisé.

## Import de l’ancien fichier

Utilisez **Importer JSON…** pour importer un ancien export JSON. L’application reconnaît un tableau d’articles ou un objet avec une propriété `items`/`inventory`; les photos déjà intégrées sous forme de data URL sont converties localement en Blob et stockées séparément. Après import, l’application demande l’enregistrement dans le fichier JSON choisi.

Les navigateurs ne garantissent pas la conservation indéfinie du stockage local. Les photos peuvent être perdues si les données du site/navigateur sont effacées. Le fichier JSON sauvegarde les champs texte et les références; il ne constitue pas une archive des photos. Pour une sauvegarde réellement complète avec récupération des photos sur un autre ordinateur, une future exportation d’archive contenant plusieurs fichiers sera nécessaire.

## Limites de cette première version

- L’API de sauvegarde automatique du fichier n’est pas standardisée dans tous les navigateurs et exige une autorisation utilisateur.
- Les photos ne sont pas réécrites vers le disque dans des fichiers séparés; elles sont séparées des lignes d’inventaire dans IndexedDB.
- La conversion WebP est locale. Si le navigateur ne peut pas produire du WebP, l’image importée est conservée dans son format binaire d’origine.
- La sauvegarde des données ne remplace pas une copie de sécurité externe du profil du navigateur.
