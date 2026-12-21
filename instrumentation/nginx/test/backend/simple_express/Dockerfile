FROM node:26.15.1-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33

COPY package.json package-lock.json index.js /
RUN npm install --production

CMD ["node", "index.js"]
