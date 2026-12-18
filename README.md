<div align="center">

# EloGym

**Site institucional + sistema de montagem de treinos para academias de bairro.**

Troque a ficha de papel por um treino digital, com vídeo/GIF de cada exercício, controle de validade e frequência dos alunos.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4-003545?logo=mariadb&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## Sobre o projeto

A **EloGym** nasceu como Trabalho de Conclusão de Curso (TCC) do Curso Técnico em Desenvolvimento de Sistemas da **ETEC Dra. Ruth Cardoso** (São Vicente, turma 3DS3) e foi pensada para resolver um problema real: academias de bairro ainda passam o treino em ficha de papel, que se perde, fica desatualizada e não mostra ao aluno como executar o exercício.

O sistema entrega duas coisas em um só lugar:

1. **Site institucional** da academia (apresentação, sobre, contato com envio direto para o WhatsApp).
2. **Sistema de treinos**, em que a professora monta a ficha de cada aluno e o aluno consulta, no celular, o que treinar naquele dia, com o GIF de cada exercício.

O primeiro cliente é a **AC Academia**, uma academia de bairro. O objetivo é, a partir dela, levar a solução a outras academias de bairro de pequeno e médio porte.

**Por que não é só mais um sistema de academia?** A AC Academia já tem cadastro de alunos e catraca com reconhecimento facial. A EloGym **não** controla acesso nem cobra mensalidade: cobre apenas o que a academia ainda não tem, que é o site e a montagem e o acompanhamento dos treinos. É uma alternativa simples e barata aos sistemas grandes de gestão, que são caros e complexos demais para uma academia pequena.

### Status

| Frente | Situação |
| --- | --- |
| TCC (ETEC) | Entregue e apresentado em 08/12/2026, com boa recepção da banca |
| Sistema | Funcional em ambiente local (XAMPP); ainda não hospedado |
| Implantação na AC Academia | Pausada; retomada prevista para 2027 |
| Vídeos/GIFs dos exercícios | Em aberto (veja [GIFs dos exercícios](#gifs-dos-exercícios)) |

---

## Funcionalidades

### Para o aluno
- Login com **CPF + senha**, com troca obrigatória de senha no primeiro acesso.
- Tela **Meu treino**: fichas A, B, C... com exercícios, séries, repetições, ordem e observações (falha, drop set etc.).
- **GIF demonstrativo** de cada exercício (toque para ampliar).
- **Marcar exercícios como feitos**, com barra de progresso (fica salvo só no celular, por treino e por dia).
- **Check-in** ao concluir o treino do dia (com opção de desfazer se tocou sem querer).
- **Ficha completa em PDF**, pela impressão do navegador, para quem prefere levar no papel.
- **Aviso de ficha vencida** e **modo escuro** (segue o tema do aparelho).
- Cada aluno só enxerga o próprio treino (o acesso é amarrado à sessão, nunca à URL).

### Para a professora
- **Painel de alunos** com idade, limitações de saúde, status da ficha e último check-in, com filtros e busca por nome.
- **Cadastro e edição de alunos**, incluindo as limitações de saúde (hipertensão, diabetes, lesões etc.).
- **Montagem de treino**: cria as fichas (A a F), escolhe os exercícios por grupo muscular e define séries, repetições e observações. As limitações de saúde do aluno aparecem em destaque na hora de montar.
- **Validade da ficha** (3 ou 4 meses, ou data personalizada), com status automático: *Sem treino*, *Em andamento*, *Em dia*, *Vence logo* (14 dias) e *Vencido*.
- **Frequência**: visão geral dos últimos 14 dias de todos os alunos e calendário mensal por aluno.
- **Catálogo de exercícios** e **limitações de saúde** editáveis pela própria professora.
- **Desativar/reativar aluno**: o acesso é pausado, mas fichas e histórico são preservados.

### Para o administrador
- Cadastro e desativação de **outros professores** (que trocam a senha no primeiro acesso).
- **Exclusão definitiva** de aluno, útil para cadastro errado ou pedido do titular pela LGPD.

---

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Back-end | PHP 8.2 (PDO com *prepared statements*) |
| Banco de dados | MySQL / MariaDB 10.4 |
| Front-end | HTML5, CSS3 e JavaScript puro |
| Ambiente de desenvolvimento | XAMPP (Apache + MariaDB) e phpMyAdmin |

---

## Segurança

- Senhas guardadas com `password_hash` e conferidas com `password_verify`.
- Consultas ao banco com PDO e parâmetros (proteção contra SQL Injection).
- `session_regenerate_id` a cada login (proteção contra fixação de sessão).
- Validação dos dígitos verificadores do CPF no cadastro.
- Telas de professor protegidas por *include* que confere, a cada página, se o usuário está logado e ativo.
- Área de administração restrita a professores com perfil `admin`.
- Saída de dados com `htmlspecialchars` nas telas.
- Dados de saúde (limitações) visíveis apenas para professores, nunca para outros alunos nem no PDF do aluno.

> Itens ainda pendentes antes de uma publicação real (token CSRF, limite de tentativas de login, HTTPS, LGPD) estão no [Roadmap](#roadmap).

---

## Estrutura do repositório

```
elogym/
├── index.html / sobre.html / contato.html   # Site institucional
├── login.php, logout.php, trocasenha.php    # Autenticação
├── meu-treino.php, concluir-treino.php      # Área do aluno
├── professor.php                            # Painel da professora
├── cadastrar-aluno.php, editar-aluno.php    # Gestão de alunos
├── montar-treino.php, criar-treino.php,     # Montagem das fichas
│   adicionar-exercicio.php, editar-item-treino.php,
│   remover-exercicio.php, excluir-treino.php
├── cadastrar-exerc.php, editar-exercicio.php, excluir-exercicio.php
├── limitacoes.php                           # Limitações de saúde
├── frequencia.php                           # Frequência e calendário
├── salvar-validade.php, status-aluno.php    # Validade da ficha e ativar/desativar
├── professores.php                          # Gestão de professores (admin)
├── includes/                                # Layout, funções e proteção de acesso
├── css/  js/  img/                          # Estilos, scripts e imagens
├── midia/                                   # GIFs dos exercícios (não versionados)
└── banco/ac_academia.sql                    # Banco completo (estrutura + dados de demonstração)
```

---

## Banco de dados

Banco `ac_academia`, com as tabelas:

| Tabela | Função |
| --- | --- |
| `alunos` | Cadastro, validade da ficha, situação (ativo/desativado) |
| `professores` | Professores e administradores |
| `grupo_muscular` | Peito, costas, bíceps, tríceps, ombro, quadríceps, posterior, glúteo, panturrilha, abdômen |
| `exercicios` | Catálogo de exercícios, com caminho do GIF |
| `treinos` | Fichas (A, B, C...) de cada aluno |
| `treino_exercicios` | Exercícios de cada ficha (séries, repetições, carga, ordem) |
| `limitacoes_saude` | Siglas e descrições (PA, DB, LJ, LO...) |
| `aluno_limitacoes` | Relação entre alunos e limitações |
| `checkins` | Dias em que o aluno concluiu o treino (no máximo um por aluno por dia) |

Todos os dados do dump são fictícios, criados para demonstração. Não há nenhum aluno real no repositório.

---

## Como rodar localmente

### Pré-requisitos
- [XAMPP](https://www.apachefriends.org/) (ou outro ambiente com PHP 8.x + MySQL/MariaDB)
- Git

### Passo a passo

1. **Clone o repositório** dentro da pasta pública do servidor:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/guedez31/elogym.git
   ```

2. **Crie o banco** `ac_academia` no phpMyAdmin (collation `utf8mb4_general_ci`) e importe o arquivo único:
   ```
   banco/ac_academia.sql
   ```
   Ele já traz a estrutura atualizada e dados de demonstração (alunos, fichas e frequência). Não há migrações separadas para aplicar.

3. **Crie o arquivo `conexao.php`** na raiz do projeto. Ele fica fora do Git de propósito (`.gitignore`) porque guarda a senha do banco:
   ```php
   <?php
   $host = 'localhost';
   $port = '3306';          // padrão do XAMPP; o dump foi gerado numa instalação na porta 3307, ajuste se precisar
   $db   = 'ac_academia';
   $user = 'root';
   $pass = '';

   $pdo = new PDO(
     "mysql:host=$host;port=$port;dbname=$db;charset=utf8mb4",
     $user,
     $pass,
     [
       PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
       PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
     ]
   );
   ```

4. **Acesse** `http://localhost/elogym/` (ou o nome da pasta onde clonou) e entre em `login.php`.
   Alunos e professores usam o **CPF (só números) + senha**.
   Para testar com os dados de demonstração: CPF `222.333.444-55` (administradora) e senha `password`. Todos os usuários fictícios do dump usam essa mesma senha, que **nunca deve ser usada fora do ambiente local**.

### GIFs dos exercícios

Os GIFs da pasta `midia/` foram baixados de terceiros apenas para a demonstração do TCC e **não podem ir para produção** (direitos autorais, além de pesarem cerca de 240 MB). Sem eles, os exercícios aparecem normalmente, só que com um ícone no lugar da demonstração.

A direção decidida é **gravar vídeos próprios** dos exercícios mais usados na própria academia, em MP4 curto e em loop, bem mais leve que GIF, com upload pela tela do professor. Enquanto isso não existir, a versão de produção deve seguir sem mídia.

---

## Roadmap

### Antes de colocar no ar
- [ ] Vídeos próprios dos principais exercícios (ou publicar sem mídia)
- [ ] Token CSRF nos formulários e limite de tentativas de login
- [ ] HTTPS, hospedagem e domínio oficiais
- [ ] LGPD: política de privacidade e consentimento para o registro de limitações de saúde
- [ ] Remover arquivos de teste (`gerar-hash.php` e `teste-conexao.php`) e começar o banco de produção sem dados fictícios
- [ ] Definir se o aluno pode fazer dois check-ins no mesmo dia (hoje o banco aceita só um)

### Melhorias planejadas
- [ ] Modelos de treino (aplicar uma ficha pronta a vários alunos)
- [ ] Reordenar exercícios da ficha e arquivar fichas antigas
- [ ] Registro de carga e evolução do aluno
- [ ] Recuperação de senha por e-mail ou WhatsApp
- [ ] Upload de mídia pela tela do exercício
- [ ] PWA (ícone na tela inicial do celular)
- [ ] Configuração por academia (nome, cores e contatos) para atender outras academias

### Negócio
- [ ] Implantação na AC Academia (prevista para 2027) e expansão para outras academias de bairro

---

## Equipe

Projeto desenvolvido pelo grupo do TCC da turma 3DS3, ETEC Dra. Ruth Cardoso:

- Arthur Figueiredo
- Gabriel Guedes ([@guedez31](https://github.com/guedez31))
- Gustavo Henrique
- Leonardo Braz
- Lidiany Priscylla

---

## Licença

© 2026 EloGym. Todos os direitos reservados.
O código é disponibilizado publicamente para fins de portfólio e avaliação acadêmica. Uso comercial, cópia ou redistribuição dependem de autorização da equipe.
