### Prerequisites
1. Node 12.x LTS
2. Git
3. Read + Write + Management (E2E Secrets) access to this repository

### Instructions
1. Fork this GitHub Action repository into your own namespace
2. Clone your own repo by `git clone https://github.com/<your_namespace>/functions-action.git`
3. Change your directory `cd functions-action`
4. Install node dependencies `npm install`
**WARNING:** In the current state of the repo, the action is not able to run locally.

### How to update source code
Head to `./src` and focus on changing the `*.ts` file. After that, ensure new unit test cases are added in `./tests` folder by changing those `*.spec.ts` files.

### How to run unittest cases
1. To run all tests across all different cases: `npm run test`
2. To run unit tests on a specific file: `npm run test-file <file_path> (e.g. npm run test-file .\tests\utils\client.spec.ts)`