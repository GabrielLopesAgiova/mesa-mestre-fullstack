FROM node:20

# instala pnpm como root
RUN npm install -g pnpm @nestjs/cli

# volta pro usuário seguro
USER node

WORKDIR /workspaces