## Étapes de la réflexion : 
1 - Comprendre comment fonctionne les arguments va_arg avec stdarg.
2 - Faire une fonction pour chaque flag qu'ils demandent (%c tu fais un ft_putchar, %s, putstr, %d putnbr, %x hexa etc..)
3 - Petit parseur dès que l'on voit un  %*, utiliser la fonction adéquate
Découper les if dans le parser en plein de fonctions pour gagner des lignes 
4 - retourner le nombre de caractères affichés


## Déroulement du code :

1. Déclare mes macro va_list, va_start. Initialisation du curseur
2. Tant que j'ai pas fini de parcourir mon paramètre "format", 
> Si j'ai pas un % je print le contenu de "format",
> Si j'ai un %, je skip le % (index++) puis j'appelle ft_parser
3. Dans ft_parser, je déclare mes variables puis je regarde la lettre (ou symbole) qui est après le %. J'appelle une fonction en conséquence. 
> Si j'ai un signe % : je print puis ++
> Si j'ai un c : ft_putchar
> Si j'ai un s : ft_putsr
> Si j'ai un d ou un i : ft_putnbr
> Si j'ai un u : ft_unsigned (decimal non signe - valeur max de 4294967295) 
> Si j'ai un x : ft_putnbr_hexa_min (hexadecimal non signe - x -> abcdef)
> Si j'ai un X : ft_putnbr_hexa_maj (hexadecimal non signe - X -> ABCDEF)
> Si j'ai un p : ft_putstr + ft_putnbr_hexa_min (void* en hexadecimal)
4. va_end 
5. Retourner "index", soit la longueur print 


---

A l'avenir, il serait interessant de placer le compteur dans une structure 👍 


EXEMPLE :

1. On definit la structure :

`typedef struct s_printf {`
    `va_arg list;`
    `size_t count;`
`}               t_printf;`

Avec une fonction que l'on peut appeler directement ensuite : 

`t_printf *get_printf()`
`{`
    `static t_printf *tf;`

    `if (!tf)`
    `{`
        `tf->list = NULL;`
        `tf->count = 0;`
    `}`
    `return (tf);`
`}`

De cette maniere, on a plus besoin de mettre un "count++;", on appelle juste la fonction get_prinft()