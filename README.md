# Praticando C

Repositório pessoal para reunir estudos, exercícios, trabalhos académicos e projetos desenvolvidos em linguagem C. A ideia é manter num só lugar materiais de diferentes disciplinas e etapas de aprendizagem, desde exercícios curtos até projetos maiores.

## Como o repositório será organizado

Cada trabalho ou projeto deve ficar numa pasta própria, com os seus ficheiros-fonte e, quando necessário, um README com objetivo, requisitos, instruções para compilar e exemplos de utilização. Assim, novos projetos podem ser adicionados sem misturar códigos ou dependências diferentes.

## Conteúdo atual

A pasta `Lista_1/` contém exercícios introdutórios de programação. Os ficheiros `.c` são os códigos-fonte que podem ser compilados em diferentes sistemas. As pastas `output/` contêm alguns executáveis `.exe` para Windows; para estudar ou executar noutro sistema, compile o ficheiro `.c` correspondente.

## Compilar um programa

É necessário ter um compilador C instalado, como GCC, Clang ou MinGW-w64. Por exemplo, para compilar uma atividade no Linux ou macOS:

```bash
gcc -std=c11 -Wall -Wextra Lista_1/activity_1.c -o activity_1
./activity_1
```

No Windows com MinGW-w64:

```powershell
gcc -std=c11 -Wall -Wextra Lista_1/activity_1.c -o activity_1.exe
.\activity_1.exe
```

Troque `activity_1.c` pelo ficheiro-fonte que pretende compilar. Cada atividade tem a sua própria função `main`, por isso compile um ficheiro de cada vez.

## Tecnologias

- Linguagem C
- GCC, Clang ou MinGW-w64
- Git e GitHub
