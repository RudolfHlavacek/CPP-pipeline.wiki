Welcome to the CPP-pipeline wiki!

# TIP: Nastavení Visual Studia
```
1. V "Solution Exploreru" klik na ikonu "Show All Files". Ukáže skutečnou stromovou strukturu. Vytvořit složku src, do ní dávat zdrojáky.

2. V "Solution Exploreru" PTM na název projektu -> Properties.
Dát "All Configurations" a "All Platforms".
Klik na "Configuration Properties" -> klik "General".
Přepsat Output Directory a Intermediate Directory (bez tagů):
    <OutDir>$(SolutionDir)bin\$(Platform)\$(Configuration)\</OutDir>
    <IntDir>$(SolutionDir)bin\intermediates\$(Platform)\$(Configuration)\</IntDir>
---> Binárky potom nebudou rozházeny ve dvou složkách, ale budou v složce "bin"

```

> 1. V "Solution Exploreru" klik na ikonu "Show All Files". Ukáže skutečnou stromovou strukturu. Vytvořit složku src, do ní dávat zdrojáky.

> 2. V "Solution Exploreru" PTM na název projektu -> Properties.
> Dát "All Configurations" a "All Platforms".
> Klik na "Configuration Properties" -> klik "General".
> Přepsat Output Directory a Intermediate Directory (bez tagů):
>     <OutDir>$(SolutionDir)bin\$(Platform)\$(Configuration)\</OutDir>
>     <IntDir>$(SolutionDir)bin\intermediates\$(Platform)\$(Configuration)\</IntDir>
> ---> Binárky potom nebudou rozházeny ve dvou složkách, ale budou v složce "bin"
