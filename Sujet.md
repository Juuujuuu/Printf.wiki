## # To do : 
Vous devez recoder la fonction printf de la libc. Vous ne devez pas gérer de buffer, contrairement au vrai printf
Vous devez gérer les conversions suivantes : cspdiuxX%


## # Prototype : 
Le prototype de ft_printf devra être int ft_printf(const char *, ...);


## # Une petite description des conversions requises :
* %c imprime un seul caractère.
* %s imprime une chaîne de caractères.
* %p L’argument de pointeur void * est imprimé en hexadécimal.
* %d imprime un nombre décimal (base 10).
* %i imprime un entier en base 10.
* %u imprime un nombre décimal non signé (base 10).
* %x imprime un nombre en hexadécimal (base 16).
* %% imprime un signe de pourcentage.

## # Valeur de retour : 
Cette fonction permet de retourner le nb de caracteres affiches 