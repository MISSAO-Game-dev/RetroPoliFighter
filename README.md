# Missão - O Jogo de Luta Político Brasileiro

![Banner do Jogo](https://via.placeholder.com/800x400.png?text=Missao+-+Hadouken+no+Sistema)  
*(Substitua pelo banner real do jogo ou uma arte conceitual quando disponível)*

## Bem-vindo ao Missão!

**Missão** é um jogo de luta beat 'em up em desenvolvimento, inspirado nos clássicos como Streets of Rage e Final Fight, mas com uma temática única: a política brasileira sem papas na língua!

Aqui, candidatos e figuras políticas viram lutadores épicos, dando Hadouken na corrupção, Shoryuken em promessas não cumpridas e combos devastadores no "sistema". O jogo usa como referência o icônico **Street Fighter** para golpes especiais, mas roda na engine **OpenBOR**, perfeita para beat 'em ups side-scrolling cheios de ação, inimigos em tela e co-op local.

O foco é zoera responsável: rir da política, criticar hipocrisias de todos os lados e imaginar um Brasil onde os problemas se resolvem na porrada (virtual, claro!).

### Status Atual
- Em desenvolvimento inicial.
- Usando **OpenBOR** como engine base (customizações em sprites, níveis, scripts e mecânicas).
- Personagens, golpes e cenários em criação (baseados em caricaturas políticas genéricas ou inspiradas).
- Comunidade no Discord: [Link para o servidor](https://discord.com/channels/1448727856417996842/1448727857718366304) – Venha participar!

## Tecnologias Usadas
- **Engine**: OpenBOR (open-source, royalty-free, comunidade ativa em [ChronoCrash](https://www.chronocrash.com/)).
- Ferramentas: Sprites em Pixel Art (Aseprite ou similar), scripts customizados, áudio e dublagens comunitárias.
- Plataformas alvo: PC (Windows/Linux), possivelmente ports para Android/Wii/Switch via builds OpenBOR.

## Como Jogar (Versão em Desenvolvimento)
1. Baixe a engine OpenBOR mais recente em [GitHub oficial](https://github.com/DCurrent/openbor) ou ChronoCrash.
2. Coloque o arquivo .pak do jogo na pasta `/Paks`.
3. Rode o executável e selecione o mod "Missão".

*(Versões de teste serão compartilhadas no Discord em breve!)*

## Screenshots
*(Adicione imagens aqui quando disponíveis)*
- ![Screenshot 1](https://github.com/user-attachments/assets/d4dfae43-7757-4cc1-afa4-56a98227f1b0)
- ![Screenshot 2](https://github.com/user-attachments/assets/e5de248a-3655-465c-ad95-698daf918dc7)
- ![Screenshot 3](https://github.com/user-attachments/assets/c8eced7b-4689-474e-9244-858879db891d)

## Como Contribuir
Adoramos contribuições! Se você manja de pixel art, programação (scripts OpenBOR), dublagem, design de níveis, ideias de personagens/golpes ou testes de bugs, junte-se a nós!

### Regras Gerais
- Respeite o Código de Conduta: Nada de discurso de ódio, discriminação ou conteúdo ilegal. Zoera sim, mas com responsabilidade.
- O jogo é sátira política neutra – critique ideias, não pessoas.
- Todo conteúdo deve ser original ou com licença livre (evite problemas de copyright com sprites reais).

### Como Abrir uma Issue
- Use o GitHub Issues para reportar bugs, sugerir features ou ideias.
- Templates recomendados:
  - **Bug**: Descreva o problema, passos para reproduzir, versão do OpenBOR e prints/vídeos.
  - **Sugestão de Personagem/Golpe**: Nome, referência política (genérica), ideias de moveset.
  - **Feature**: Exemplo: "Adicionar co-op online" ou "Novo cenário: Planalto em chamas".

### Como Criar um Pull Request (PR)
1. Fork o repositório.
2. Crie uma branch descritiva (`feature/novo-personagem-lulao` ou `fix/bug-no-combo`).
3. Faça suas alterações (sprites na pasta `/data/chars`, níveis em `/data/levels`, etc.).
4. Teste localmente com OpenBOR.
5. Commit claro e descritivo.
6. Abra o PR referenciando a issue relacionada (ex: "Closes #42").
7. Espere review da equipe – podemos pedir ajustes!

**Dicas OpenBOR**:
- Consulte o [manual oficial](https://chronocrash.com/obor/wiki/) para sintaxe de TXT e scripts.
- Use paletas consistentes (256 cores).
- Teste em múltiplas resoluções.

### Áreas que Precisamos de Ajuda
- Pixel artists para sprites de personagens e inimigos.
- Dubladores para bordões engraçados ("Ora ora ora!" político).
- Level designers.
- Testers para balanceamento de combos e dificuldades.

# FAQ – MVP Beat’n’Up (OpenBOR)

## 🎮 Por que o MVP está sendo feito em um beat’n’up?
O gênero **beat’n’up** permite criar uma demonstração jogável e divertida com **menos esforço de produção**.  
Como os personagens têm menos animações e movimentos que um jogo de luta, conseguimos entregar algo funcional rapidamente sem abrir mão de qualidade e impacto visual.

---

## ⚙️ Por que usar o OpenBOR?
O **OpenBOR** é uma engine **aberta e acessível**, ideal para projetos colaborativos e protótipos rápidos.

- **No-code:** Não é necessário saber programar para contribuir.  
- **Compatibilidade ampla:** Roda em Windows, Linux, Android, TV Box e outros.  
- **Portabilidade:** É só baixar e jogar — sem complicações de instalação.  
- **Comunidade ativa:** Fácil de encontrar suporte, exemplos e recursos prontos.

---

## 🐉 Por que o MVP é inspirado em *Golden Axe*?
O **Golden Axe 3** já traz um universo **Dark Fantasy** que combina perfeitamente com o conceito do nosso jogo.  
Além disso:
- É visualmente familiar e fácil de adaptar.  
- Reduz drasticamente o tempo de criação de assets e sprites.  
- Permite comunicar rapidamente o estilo e o tom do projeto.  

---

## 🧩 Por que não usar Unreal, Unity ou MUGEN?
Vamos chegar lá — mas **não no MVP**.  
Essas plataformas serão usadas **em fases seguintes**, quando já tivermos:
- Uma equipe estruturada.  
- Uma base visual validada.  
- Um conceito testado e aprovado.  

O OpenBOR é o caminho mais eficiente agora porque foca no **menor esforço com o maior impacto possível**.

---

## 🤝 Como posso ajudar no desenvolvimento?
Quer contribuir? É simples!  
1. Acesse a **[lista de personagens](#)** (adicione o link quando disponível).  
2. Escolha o personagem que deseja converter.  
3. Crie uma **issue** com o nome do personagem e o tipo de conversão.  
4. Faça uma **branch** com o nome do personagem.  
5. Converta os sprites na pasta `char/`.  
6. Envie os arquivos via **pull request** ou diretamente à equipe.

---

## 🚀 Qual o objetivo principal do MVP?
O MVP serve para **testar o processo, reunir pessoas engajadas e montar a equipe principal**.  
Com ele, identificamos quem realmente quer colocar a mão na massa para, depois, construir jogos mais complexos com base sólida.

---

## 🌍 E depois do MVP?
Após o MVP, surgem **novas histórias, jogos e possibilidades de expansão**.  
A proposta é manter o projeto aberto, experimental e colaborativo — incentivando a comunidade a criar, adaptar e inovar junto.

---

> 💡 **Resumo:** o OpenBOR é nossa porta de entrada — leve, acessível e ideal para prototipagem rápida.  
> Este projeto é o primeiro passo para algo maior, construído por todos que realmente querem fazer parte da criação.

Juntos, vamos dar um **Shoryuken no sistema**!

**HADOUKEN NA CORRUPÇÃO!** ⚔️🇧🇷

Repositório mantido pela comunidade do Discord. Qualquer dúvida, grita no #devops ou #general!

Última atualização: Dezembro 2025
