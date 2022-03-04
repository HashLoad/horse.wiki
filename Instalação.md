# Utilizando o Boss (Gerenciador de dependências)
Assumindo que já tenha instalado o Boss em sua máquina, crie um diretório para salvar a sua aplicação, e torne o seu diretório ativo.
```cmd
$ mkdir my-api
$ cd my-api
```

Use o comando boss init para criar um arquivo boss.json para a sua aplicação. Para obter mais informações sobre como o Boss funciona, clique [aqui](https://github.com/HashLoad/boss).

```cmd
$ boss init
```

Este comando vai solicitar várias informações, como o nome e versão da sua aplicação. Por enquanto, é possível simplesmente pressionar ENTER para aceitar os valores padrões, ou então adicionar um `--quiet` na frente do comando ficando assim:

```cmd
$ boss init --quiet
```

Com a sua aplicação salva no diretório my-api e com o Boss inicializado, instale o Horse utilizando o comando:

```cmd
$ boss install horse
```

# Instalação manual

Se você escolher pela instalação manual, basta adicionar o seguinte diretório em seu projeto, acessando `Project > Options > Building > Delphi Compiler >  Search path

```
../horse/src
```