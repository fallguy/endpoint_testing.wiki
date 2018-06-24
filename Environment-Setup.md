Clone down the repo:
* `git clone https://github.com/fallguy/endpoint_testing.git`

Go into the root directory:
* `cd endpoint_testing`

For installation reference: https://aws.github.io/aws-amplify/media/quick_start

Install npm:
* `npm install`
* `npm install --save react-router-dom`
* `npm install --save aws-amplify`
* `npm install --save aws-amplify-react`
* `npm install -g awsmobile-cli`

Setup aws credentials:
* `awsmobile configure`
  * [Add your access key]
  * [Add your secret access key]
  * [Set region to `us-west-1`]

Initialize the aws backend:
* `awsmobile init b7429004-6cdf-4f46-a3d2-a59bdb134c1e `

[Follow the commands in your terminal]

Start the application:
* `npm start`