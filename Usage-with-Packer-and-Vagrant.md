Packer and Vagrant require the Phagrancy's API token specified in its [[.env file|.env-Configuration-File]] to be provided as an environment variable as per [Hashicorp documentation](https://www.vagrantup.com/docs/vagrant-cloud/users/authentication.html).

## Packer

### `vagrant-cloud` post-processor

```
  ...
  "post-processors": [                              
    {   
      "type": "vagrant"
      "output": "box/{{.Provider}}/ubuntu1404-{{user `cm`}}{{user `cm_version`}}-{{user `version`}}.box",
    },
    {
      "type": "vagrant-cloud",
      "name": "upload",
      "access_token": "change-token",
      "box_tag": "myusername/ubuntu",
      "vagrant_cloud_url": "http://phagrancy.example.com/api/v1",
      "version": "1.0.0"
    }
  ]
```

### `atlas` post-processor
`export ATLAS_TOKEN=badpassword`

Add something like the following to your `.json` Packer file. For Packer versions <= 0.8.2, use `server_address`, *not* `atlas_url`.
```
  ...
  "post-processors": [                              
    {   
      "output": "box/{{.Provider}}/ubuntu1404-{{user `cm`}}{{user `cm_version`}}-{{user `version`}}.box",
      "type": "vagrant"
    },  
    {   
      "type": "atlas",
      "artifact": "myusername/ubuntu",
      "artifact_type": "vagrant.box",
      "atlas_url": "http://phagrancy.example.com/",
      "metadata": {
        "provider": "virtualbox",
        "version": "1.0.0"
      }   
    }   
  ], 
  ...
```

## Vagrant

To use a Phagrancy-hosted box with Vagrant both ATLAS_TOKEN and VAGRANT_SERVER_URL must be set. This can be set as an environment variable *or* as part of the `Vagrantfile`. Here is an example `Vagrantfile` with the server URL and API token set.
```ruby
ENV['VAGRANT_SERVER_URL'] = 'http://phagrancy.example.com'
ENV['ATLAS_TOKEN'] = 'badpassword'
Vagrant.configure(2) do |config|
  config.vm.box = "myusername/ubuntu"
end
```