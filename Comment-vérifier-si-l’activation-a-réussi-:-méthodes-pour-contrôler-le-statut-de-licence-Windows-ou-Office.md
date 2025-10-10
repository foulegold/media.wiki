Après avoir exécuté une activation de Windows ou d’Office — peut-être en utilisant un [kms tool](https://kmspico.tech/) ou via une activation officielle — il est essentiel de confirmer que l’activation s’est déroulée correctement. Sans cette vérification, vous risquez de rester en mode non activé, avec des fonctionnalités limitées ou des messages de rappel. Cet article présente des méthodes concrètes, simples et formelles, pour vérifier le statut de licence après activation.

## **Pourquoi il faut vérifier l’activation**

Une activation incorrecte peut rendre certaines fonctions inaccessibles (par exemple les mises à jour, la personnalisation de l’interface, la désactivation des notifications).

Les audits ou contrôles doivent prouver que l’installation possède une licence valide.

Vérifier vous évite de découvrir un problème plus tard, quand il est plus difficile à corriger.

## **Méthodes de vérification pour Windows**

### **Utiliser les Paramètres système**

- **Ouvrez** Paramètres > Mise à jour et sécurité > Activation.
- **Le statut doit indiquer** « Windows est activé » ou « Activation réussie ».
- **Si une clé de produit est affichée**, elle doit correspondre à la version installée.
- **Cette méthode est** simple et visuelle, accessible à tout utilisateur standard.

### **Utiliser la commande « slmgr » (Script de gestion de licence Windows)**

- **Exécutez** une commande dans une fenêtre Invite de commandes (cmd) en mode administrateur : slmgr /xpr
- **Résultat attendu :** « The machine is permanently activated » ou une date d’expiration selon le type de licence.
- **Autre commande utile : slmgr /dli**
- **Elle affiche** des informations de licence détaillées (ID de produit, statut de licence).

### **Vérification via PowerShell**

- **Ouvrez PowerShell** en tant qu’administrateur et entrez :

```jsx
Get-CimInstance -Class SoftwareLicensingProduct | Where-Object { $*.ApplicationId -like "Office" -or $*.Name -like "*Windows*" } | Select-Object Name, LicenseStatus
```

- **LicenseStatus = 1** indique une licence valide et activée.
- **D’autres codes** signalent un échec, une licence en attente ou non activée.

### **Vérification via l’outil de diagnostic (« Activation Troubleshooter »)**

- **Sur les versions récentes de Windows 10/11 :**
- **Allez dans** Paramètres > Mise à jour et sécurité > Activation.
- **Cliquez sur** Dépanner ou Résolution des problèmes si disponible.
- **L’outil analyse** l’état et propose des corrections si nécessaire.

## **Méthodes de vérification pour Office**

### **Vérifier dans une application Office**

- **Ouvrez** une application Office (Word, Excel, PowerPoint).
- **Allez dans** Fichier > Compte ou Office (Compte).
- **Le statut doit indiquer** « Produit activé » ou « Licence valide » avec les détails de la version.
- **Si des alertes apparaissent**, comme « Activer Office », l’activation a échoué.

### **Utiliser la commande ospp.vbs**

- **Dans une invite de commandes** en mode administrateur, naviguez jusqu’au dossier Office (par exemple `C:\\Program Files\\Microsoft Office\\Office16`) et exécutez : cscript ospp.vbs /dstatus
- **Le résultat affiche :**
- **La clé partielle utilisée**
- **Le statut de licence**
- **Le canal d’activation** (MAK, KMS, etc.)

### **PowerShell et les API Office**

- **Dans PowerShell : Get-OfficeProductInfo | Select-Object Name, LicenseStatus**
- **Ou utilisation** de modules spécifiques fournis par Microsoft pour extraire le statut de licence.

## **Comparatif des méthodes pour Windows et Office**

| Contexte | Méthode | Type d’information fourni | Niveau requis |
| --- | --- | --- | --- |
| Windows | Paramètres → Activation | Statut visuel simple | Faible |
| Windows | slmgr /xpr / slmgr /dli | Statut activation, date, ID | Moyen |
| Windows | PowerShell (Get-CimInstance) | Détails multiples, statut des produits | Moyen / élevé |
| Office | Application Office → Compte | Statut d’activation | Faible |
| Office | cscript ospp.vbs /dstatus | Clé, canal, statut | Moyen |
| Office | PowerShell ou API | Informations détaillées | Élevé |

## **Bonnes pratiques après vérification**

- **Si l’activation ne s’est pas faite**, relancez le processus d’activation officiel ou via le service client Microsoft.
- **Ne modifiez pas** les fichiers système de licence sans guide officiel.
- **Si vous avez utilisé** un kms tool pour activer, vérifiez les conditions de licence : un tel outil n’est pas approuvé officiellement.
- **Gardez une copie** de la clé de produit et des justificatifs d’achat.
- **En cas de changement matériel** (carte mère, disque), refaites la vérification de licence.

## **FAQs**

### **Comment savoir si Windows est activé définitivement ?**

La commande `slmgr /xpr` indique si l’activation est permanente ou si une date d’expiration est définie.

### **Que signifie « LicenseStatus = 1 » dans PowerShell pour Office ou Windows ?**

Cela signifie que la licence est valide et que le produit est activé.

### **Puis-je activer Windows ou Office à l’aide d’un kms tool ?**

Techniquement, certains utilisent des kms tool pour activer hors des canaux officiels ; toutefois ce n’est pas légal ni conforme aux conditions d’utilisation Microsoft. La vérification d’activation ne garantit pas la validité légale de la licence.

### **Que faire si l’activation semble réussie mais que des messages d’alerte apparaissent ?**

Exécutez l’outil de dépannage d’activation, réinitialisez la licence via les commandes `slmgr` ou `ospp.vbs`, ou contactez le support Microsoft.

### **Puis-je vérifier le statut de licence sur plusieurs machines à distance ?**

Oui : via un script PowerShell exécuté à distance ou via des outils de gestion centralisée (WSUS, SCCM). Le script obtient les informations des commandes précédentes sur chaque machine.

### **L’activation change-t-elle après une mise à jour majeure de Windows ?**

Dans la plupart des cas, Windows conserve l’activation après les mises à jour majeures. Mais il est recommandé de revérifier, car un changement matériel ou une réinstallation partielle peut affecter le statut.

## **Conclusion**

Vérifier que l’activation de Windows ou d’Office a réussi est une étape indispensable pour garantir la pleine utilisation du système et éviter les blocages ultérieurs. Les méthodes incluent l’interface graphique, les commandes système (`slmgr`, `ospp.vbs`), les scripts PowerShell et les outils de dépannage. Après activation, surtout lorsqu’un kms tool est utilisé, il reste crucial de confirmer la validité effective de la licence. Adoptez les vérifications présentées ici pour assurer la conformité et le bon fonctionnement de vos installations.