Welcome to the district-voting wiki!

# Starting The Service

`
npm install
`

for Production

`
node server.js
`

for Development

`
npm run dev
`

# Configure The Service

Create a config.js

`
module.exports = {

  mnemonic: 'this is the mnemonic to your ethereum wallet for deploying the contract and populating data',

  network: 'https://rinkeby.infura.io/networkgoeshere',

  voteContractAddress: '0x1797e6391A50d8C7D35C766ceB7A9AE2ff4bBA44',

  title: 'District Title goes here'

};
`

# Deploy Contract

`
npm run deploy
`

When the deploy is finished it will give you a contract address, update your config.js with this address.

# Populate Data

Create a CSV file similar to scripts/example.csv the single quotes around the Ethereum addresses are mandatory unfortunately e.g.

`
address,land
'0x7B6D130947363910Da68fDF6B6A3fD1Ea5C2F0f8',1
'0xa3fDfA2CB362164d1C9C6b3FC7fE2EE46985d6D8',2
'0xAC5A05433a757bc02f61B2990cB7dCf4d87d4Aa1',4
`

`
npm run register path/to/csv
`


