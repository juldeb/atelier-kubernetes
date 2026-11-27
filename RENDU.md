# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** DE BARROS Julien
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il affiche 3 machine, on a : 1 serveur et 2 agents
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > La commande nous montre les conteneur docker actuellement en cours d'éxécution.
   Un "noeud" concrètement c'est un conteneur docker.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >On a 3 objetsqui ont été créer
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >L'ancien pod à été supprimé et un nouveau pod à été créé immédiatemeent.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non puisque le nouveau pod repart d'une nouvelle image nginx donc toute modification est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le pod à été supprimé ce qui a coupé le tunnel TCP.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > "Create" créé l'objet et ne fonctionne pas si celui-ci existe déjà. "Apply" lui créé ou met à jour selon l'état actuel.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le "selector" filtre les pods qui rçoivent les le trafic. Si aucun pod ne correspond les requêtes échounet.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   kubectl get pods -l app=site -o wide
NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
site-5649f45598-k5ggv   1/1     Running   0          4m49s   10.42.1.7   k3d-lab-agent-1    <none>           <none>
site-5649f45598-m8864   1/1     Running   0          4m40s   10.42.2.8   k3d-lab-server-0   <none>           <none>
site-5649f45598-pvh5f   1/1     Running   0          4m55s   10.42.0.9   k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod avait le statut ErrImagePull puisque l'image nginx:9.99 n'existe pas sur Docker Hub. 
    La cause exacte s'obtient avec kubectl describe pod -l app=site .
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, le site restait accessible. Le rolling update n'a pas pu remplacer les anciens pods, les 3 pods en nginx:1.28 continuaient de tourner et de servir le trafic.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://didactic-space-guide-5ggrrv4996p634gj5-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, Portainer et kubectl parlent du même Deployment mario. Les deux accèdent à la même API Kubernetes — Portainer est juste une interface graphique par-dessus kubectl.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
