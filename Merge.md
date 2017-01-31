###MERGE
Para fazer merge de um branch ao seu branch ativo:

- Abra o Cmder.

- Vá até a pasta do seu repositório local.

- Digite:
```sh 
git merge <branch>
```

Você é responsável por fazer o merge de conflitos manualmente editando os arquivos exibidos pelo git. Depois de alterar, você precisa marcá-los como merged com :
```sh 
git add <arquivo>
```

Antes de fazer o merge das alterações, você pode também pré-visualizá-as usando
```sh
git diff <branch origem> <branch destino>
```

[<< Voltar ao índice](https://bitbucket.org/codesollutions/biblioteca/wiki/#)