<a className="gh-badge" href="https://datahub.io/core/core-datasets"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

The first 74 datasets of DataHub's Core collection, as listed in 2017 and 2018. Kept for reference and no longer updated: Core now holds many more, all at [datahub.io/core](https://datahub.io/core).

## Registry

`core-list.csv` has one row per dataset: its name, its GitHub address, how often it was updated, and whether it passed the checks run at the time. To propose a dataset today, open an issue in the [Commons](https://github.com/datasets/commons/issues).

## Core Dataset Tools

### Installation

``` 
$ npm install
```

### Usage

* Environmental variables

`DOMAIN` - testing or production environment. For example: https://datahub.io
`TYPE` - type of dataset. For example: examples or core

```
node index.js [COMMAND] [PATH]

# PATH - path to csv file
```

#### Clone datasets

To clone all core datasets run the following command:

`node index.js clone [PATH]`

It will clone all core datasets into following directory: `data/${pkg_name}`

#### Check datasets

To check all core datasets run the following command:

`node index.js check [PATH]`

It will validate metadata and data according to the latest spec. 

#### Normalize datasets

To normalize all core datasets run the following command:

`node index.js norm [PATH]`

It will normalize all core datasets into following directory: `data/${pkg_name}`

#### Push datasets

To publish all core data packages run the following command:

`node index.js push [PATH]`

### Running tests

We use Ava for our tests. For running tests use:

```
$ [sudo] npm test
```

To run tests in watch mode:

```
$ [sudo] npm run watch:test
```
