### Step 1
`$ rails new skooter_test --database=postgresql`

### Step 2
`$ rails db:create`

### Step 3
`$ rails s`

### Step 4
`$ rails g scaffold trees species:string coordinates:jsonb metadata:jsonb`

### Step 5
`$ rails db:migrate`

### Step 6
In config/routes.rb add these lines:  
`root to: 'trees#index'`

`resources :trees `


### step 7
`$ rails active_storage:install`

### Step 8
`$ rails db:migrate`

### Step 9

`add to gemfile:`
  
`gem 'figaro'  `

### Step 10
`$ bundle install`

### Step 11
`$ bundle exec figaro install`

### Step 12
  Add this to config/application.yml:

    production:
    development:
      DOMAIN_PORT: "443"
      DOMAIN: "https://e98978bc.ngrok.io"


### Step 13

add to gemfile:

`gem 'crack'`
  
`gem "responders"`

`gem 'skooter', github: 'donBigote/skooter', branch: 'master'`

### Step 14
`$ bundle install`

### Step 15
`$ rails g skooter:install`

### Step 16
`$ rails db:migrate`

### Step 17
  Take this excel file:
  tree_survey.xlsx

  upload it in:
  https://getodk.org/xlsform/

  then download the resulting xml file:
  tree_survey.xml

### Step 18
  navigate to:
  http://localhost:3000/skooter/forms/new

### Step 19
  Fill out the form like this:
  Name: tree_survey
  Description: tree_survey  
  Upload: tree_survey.xml

### Step 20
Open another terminal window from the project location
Run:
`$ ngrok http 3000`
* You will need to set up ngrok on your machine for this to work

Then, copy the forwarding url:  
for example:
https://52b50869d779.ngrok.io

And paste it in your config/application.yml:

    production:
    development:
      DOMAIN_PORT: "443"
      DOMAIN: "https://52b50869d779.ngrok.io"

Add this line to the bottom of your development.rb

`config.hosts.clear`


Restart the server:

`$ rails s`


### Step 21

  Set up ODK Collect config in ODK Collect

  Get tree survey form

  Fill out survey

  Send survey to the app's server

### Step 22
  In controllers/skooter/odk_controller.rb

    1. replace the set_example(record) function with this:

    def set_tree(record)
      puts "=======================XML Object======================="
      puts "### XML Object: #{record}"
      puts "=======================XML Object======================="

      t = Tree.new()
       t.species = record[:species]
        if record[:coordinates] == nil
          t.coordinates = {"lat"=>"0.0", "lng"=>"0.0"}
        else  
          t.coordinates = set_coordinates(record)
        end
        t.metadata = set_metadata(record)
      t
    end

    2. replace the prepare_object(model, record) block with this:

      def prepare_object(model, record)
        puts "==============> #{model}"
        case model
        # This 'example' must be the name of the xml file, the name, and the 
        # description from http://localhost:3000/skooter/forms
        # example should be the name of the model in the example, too.
        when 'tree_survey'
          set_tree(record)
        else
          nil
        end unless model.nil? && record.nil?
      end

###Step 23

  Fill out the form and send it to the server

  Refresh your trees/index page and you should see a new tree saved in the database.

### Step 24
After you set up authorization go to `controllers/skooter/odk_controller.rb`:

and uncomment line 6:

`before_action :check_auth`

You can also control access to the forms pages in the Rails app by using a before_action in `controllers/skooter/forms_controller.rb`:
