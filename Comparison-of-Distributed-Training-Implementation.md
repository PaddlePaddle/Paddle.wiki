# Comparison of Distributed Training Implementation

## Caffe2

Caffe2 uses a "storage op" to store variables at remote side. There are two storage op implementations including: "file store", "redis store", under `caffe2/distributed/`

Caffe2 defines it's distributed training procedures at `caffe2/python/data_parallel_model.py`

To run a training job parallel, we need to call: 
The remote storage coordinator is called "rendezvous". Sample code is at [here](https://github.com/caffe2/caffe2/blob/master/caffe2/python/examples/resnet50_trainer.py)

```python
if num_shards > 1:
        # Create rendezvous for distributed computation
        store_handler = "store_handler"
        if args.redis_host is not None:
            # Use Redis for rendezvous if Redis host is specified
            workspace.RunOperatorOnce(
                core.CreateOperator(
                    "RedisStoreHandlerCreate", [], [store_handler],
                    host=args.redis_host,
                    port=args.redis_port,
                    prefix=args.run_id,
                )
            )
        else:
            # Use filesystem for rendezvous otherwise
            workspace.RunOperatorOnce(
                core.CreateOperator(
                    "FileStoreHandlerCreate", [], [store_handler],
                    path=args.file_store_path,
                )
            )
        rendezvous = dict(
            kv_handler=store_handler,
            shard_id=shard_id,
            num_shards=num_shards,
            engine="GLOO",
            exit_nets=None)
```

And then create the `data_parallel_model`:

```python
    # Create parallelized model
    data_parallel_model.Parallelize(
        train_model,
        input_builder_fun=add_image_input,
        forward_pass_builder_fun=create_resnet50_model_ops,
        optimizer_builder_fun=add_optimizer,
        devices=gpus,
        rendezvous=rendezvous,
        optimize_gradient_memory=True,
        cpu_device=args.use_cpu,
    )
```