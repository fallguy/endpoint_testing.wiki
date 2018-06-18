Clone down the repo:
`git clone https://github.com/fallguy/endpoint_testing.git`

Go into the root directory:
`cd endpoint_testing`

For installation reference: https://aws.github.io/aws-amplify/media/quick_start

Install npm:
* `npm install`
* `npm install --save react-router-dom`
* `npm install --save aws-amplify`
* `npm install --save aws-amplify-react`
* `npm install -g awsmobile-ci`

Setup aws credentials:
`awsmobile configure`
* [Add your access key]
* [Add your secret access key]
* [Set region to `us-west-1`]

Initialize the aws backend:
`awsmobile init 4b0c9621-c451-4e3f-98c4-70c47485d45d`

[Follow the commands in your terminal]

If aws-export.js is located in your root directory:
`mv aws-export.js src/`
