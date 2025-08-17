# 1. Há pipeline CI/CD?

Há fortes evidências de que o projeto foi projetado para ter um pipeline de CI/CD.

A existência de um pipeline é comprovada pelo arquivo experimento-ci-cd.yml que contém a definição do fluxo de trabalho.

Este pipeline é acionado automaticamente em cada Pull Request para a branch main e é composto por quatro etapas principais:

* **unit-test:**

    Executa os testes unitários do backend para garantir a qualidade do código antes de prosseguir.

* **build:**

    Constrói as imagens Docker para o frontend e o backend, garantindo que o projeto pode ser empacotado em ambientes isolados.

* **up-containers:** 
    
    Sobe temporariamente os containers com o Docker Compose para realizar testes de integração. Este passo simula o ambiente de produção para verificar se os serviços se comunicam corretamente.

* **delivery:**

    Cria um artefato final (um arquivo .zip do projeto) e o armazena no GitHub, pronto para ser usado para deploy em um servidor.



# 2. Há testes automatizados no pipeline?
Sim, o projeto possui testes automatizados.
A existência dos testes é comprovada pela seção "scripts" no arquivo package.json. Nela, há scripts específicos para rodar testes:

* **"test": "jest":** 

    O comando principal para executar os testes.

* **"test:watch": "jest --watch":**
    
     Para rodar os testes de forma contínua durante o desenvolvimento.

* **"test:coverage":**

     "COVERAGE=true jest": Para gerar um relatório de cobertura de testes.

O log do pipeline de CI/CD (experimento-ci-cd.yml) confirma que o comando npm test é uma etapa obrigatória que deve ser executada com sucesso para que o pipeline prossiga.


# 3. Há uso de containers?

Sim. O projeto faz uso extensivo de containers.

* **Dockerfile:**

    Os arquivos são como "receitas" para a criação das imagens dos containers. A existência de um Dockerfile para o backend e outro para o frontend indica que cada parte da aplicação é empacotada em um ambiente isolado.

* **docker-compose.yml:**

    É a principal evidência da arquitetura de containers. Ele define e orquestra a execução de três serviços distintos, cada um em seu próprio container:

    → adote-facil-postgres: O banco de dados.

    → adote-facil-backend: A API (servidor Node.js).

    → adote-facil-frontend: A interface do usuário (aplicação Next.js).

O arquivo _docker-compose.yml_ também demonstra o uso de containers de terceiros, como a imagem postgres:14-alpine, que é uma prática comum no ecossistema de containers para reutilização de soluções.

A combinação desses arquivos mostra que a aplicação completa é projetada para ser executada em containers, o que  garante um ambiente de desenvolvimento e produção consistente e isolado.


# Sugestão de melhoria
 Arquivo **Dockerfile**:

 Otimizar o dockerfile do backend usando a implementação de estágios de construção (multi-stage-build), até o presente momento o dockerfile copia tudo (incluindo arquivos desnecessários) para a imagem final e isso aumenta consideravelmente seu tamanho.

 Não possui definição de usuário não-root, o que não confere boas práticas de segurança.

## Sugestão de Dockerfile Otimizado
```
 FROM node:20-alpine AS builder
 WORKDIR /app
 
 COPY package.json package-lock.json ./
 RUN npm ci --production=false

 COPY . .
 RUN npm run generate
 RUN npm run build

 FROM node:20-alpine
 WORKDIR /app

 //Copia APENAS o necessário para produção
 COPY --from=builder /app/dist /app/dist
 COPY --from=builder /app/node_modules /app/node_modules
 CMD ["node", "dist/server.js"] 

//Configurações de segurança
RUN apk add --no-cache openssl \
    && addgroup -S appgroup \
    && adduser -S appuser -G appgroup \
    && chown -R appuser:appgroup /app
USER appuser

EXPOSE 8080
CMD ["npm", "start"]

```

## Explicação:
No estágio builder tudo é instalado, na imagem final somente dist/ e node_modules/.prisma/cliente, assim eliminando informações desnecessárias que aumentam o tamanho da iamgem final.

**COPY --from=builder /app/dist /app/dist**
* Copia o conteudo da pasta /app/dist de um estagio anterior (builder) para a pasta /app/dist do estágio atual.
Essa cópia é necessária porque, em um multistage build, cada estágio é isolado, e arquivos de um estágio só são acessíveis no próximo se forem explicitamente copiados.

**COPY --from=builder /app/node_modules /app/node_modules**

* Copia a pasta node_modules do estágio builder para o estágio atual. O que evita executar o npm install novamente no estágio final.

**CMD ["node", "dist/server.js"]**

* Define o comando padrão executado quando o container é iniciado. Nesse caso, inicia o servidor Node.js usando o arquivo dist/server.js.



O Dockerfile do frontend está corretamente configurado para desenvolvimento, e por isso deve permanecer como está. Eis os motivos:

**CMD ["npm", "run", "dev"]** Indica que o container executa o Next.js em modo desenvolvimento (next dev), com:

- Hot reload automático (atualiza o navegador quando o código é alterado).

- Ferramentas de debug (como source maps e logs detalhados).

- Turbopack (otimização de rebuilds rápidos, exclusivo para desenvolvimento).



