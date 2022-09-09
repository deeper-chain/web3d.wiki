# Platform limit
Currently, only `linux/arm64` is supported.

# Size limit
Since the device only has 8GB of storage, the container size is suggested to be smaller than 500MB.

# Mounts
The eth key file for the web3d will be mounted into the container, you can use it for paying gas fee, the password is `VGPUmPKNtBzDvCJK`.

The mount path will be `/eth.keystore`

# How to make a valid web3d container
First, you need to make a `linux/arm64` container that accepts `--task_id={unit64}`, then you can start to check if this machine has the ability to complete your task, for example, when running a stress test task, one might want to only send task from the US, so he/she would check the region of the device first before continue to launch the requests.

Then you need to race for the task using the previous got `task_id` by calling the `http://host.docker.internal:8000/race?task_id={uint64}` API.

When race is success with 
```json
{
  "success": true,
  "error": null
}
```
If the race API encounters errors, you can post on `http://host.docker.internal:8000/race` with a body looks like this:
```json
{
  "task_id": 1,
  "status": "Failed",
  "msg": "Your custom error message which will be displayed on the DEP page"
}
```

Note: If you failed to race for the task, it is better to just quit the container since this won't get any work proof.

Or if you race succuss, you can update the race status with the same API:
```json
{
  "task_id": 1,
  "status": "Success",
  "msg": "Race success"
}
```

Now you are ready to do whatever your container is designed to do.

After the job is finished, you need to call the `http://host.docker.internal:8000/complete?task_id={uint64}` API so that the contract is aware of the task completion.

Then update the complete status by posting to the `http://host.docker.internal:8000/complete` just like the race status updating API.