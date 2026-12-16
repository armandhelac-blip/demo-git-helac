# JOURNAL TP 05

## ÉTAPE 3

Pour git remote -v, je m'attendais à voir qu'en effet mon origin pointe bien vers Github, en https
Pour git branch -vv, je m'attendais à voir la branche de suivie

## ÉTAPE 7

Seul le dépot sur GitHub a bouger, donc un fast-forward tout simplement pour que le dépot local rattrape le retard. Voici la sortie :
 
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Dépaquetage des objets: 100% (3/3), 936 octets | 936.00 KiO/s, fait.
Depuis https://github.com/armandhelac-blip/demo-git-helac
   2ec995e..bec8718  main       -> origin/main
Mise à jour 2ec995e..bec8718
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

Qui confirme un fast-forward

## ÉTAPE 8

git fetch mets à jour le souvenir que mon dépot garde de l'état de GitHub, mais il ne touche pas à ma branche locale main, donc il faut un merge ou un pull pour que le main rattrape
