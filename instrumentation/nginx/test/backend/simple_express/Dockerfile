FROM node:26.14.0-alpine@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb

COPY package.json package-lock.json index.js /
RUN npm install --production

CMD ["node", "index.js"]
