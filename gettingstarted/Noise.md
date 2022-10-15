> [<< Problem Modelling ](gettingstarted/ProblemModelling) | [Getting Started](gettingstarted) |
---


Currently noise models are implemented as postprocessing steps that modify the simulated ranges. Any of the following noise models can be chained to generate complex combined noise models.
The Noise models are implented equally both on GPU and CPU.
Thus the developer can manage to apply noise to the data without downloading or uploading the data from GPU to CPU or vice versa.


1. Gaussian Noise

Apply gaussian noise $N(\mu, \sigma)$ to simulated ranges.

| Parameter |  Description  |
|:---------:|:-------------:|
| `mean` | Mean $\mu$ of normal distributed noise |
| `stddev` | standard deviation $\sigma$ of normal distributed noise |


![rmagine_noise_gaussian](../dat/img/rmagine_noise_gaussian.png)


Example CPU:

```cpp
#include <rmagine/noise/GaussianNoise.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'

// make a copy to keep the unnoised ranges
Memory<float, RAM> ranges = res.ranges;

// Base class: Noise
float mean = 0.0;
float stddev = 1.0;
NoisePtr noise = std::make_shared<GaussianNoise>(
    mean, stddev);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```

Example CUDA:

```cpp
#include <rmagine/noise/GaussianNoiseCuda.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'


// make a copy to keep unnoised ranges
Memory<float, VRAM_CUDA> ranges = res.ranges;

// Base class: NoiseCuda
float mean = 0.0;
float stddev = 1.0;
NoiseCudaPtr noise = std::make_shared<GaussianNoiseCuda>(
    mean, stddev);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```

2. Relative Gaussian Noise

Apply gaussian noise $N(\mu, \sigma_r)$ to simulated ranges. Here, the standard deviation varies depending on distance.


| Parameter |  Description  |
|:---------:|:-------------:|
| `mean` | Mean $\mu$ of normal distributed noise |
| `stddev` | standard deviation $\sigma$ of normal distributed noise |
| `range_exp` | range exponent $c$ to compute range based stddev: $ \sigma_r = \sigma \cdot r^{c} $ |

![rmagine_noise_rel_gaussian](../dat/img/rmagine_noise_rel_gaussian.png)

Example CPU:

```cpp
#include <rmagine/noise/RelGaussianNoise.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'

// make a copy to keep the unnoised ranges
Memory<float, RAM> ranges = res.ranges;

// Base class: Noise
float mean = 0.0;
float stddev = 0.2;
float range_exp = 1.1;
NoisePtr noise = std::make_shared<RelGaussianNoise>(
    mean, stddev, range_exp);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```

Example CUDA:

```cpp
#include <rmagine/noise/RelGaussianNoiseCuda.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'


// make a copy to keep unnoised ranges
Memory<float, VRAM_CUDA> ranges = res.ranges;

// Base class: NoiseCuda
float mean = 0.0;
float stddev = 0.2;
float range_exp = 1.1;
NoiseCudaPtr noise = std::make_shared<RelGaussianNoiseCuda>(
    mean, stddev, range_exp);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```

3. Uniform Dust Noise

Apply uniform dust noise to simulated ranges. Assuming some small particles could be hit by the range sensor that are not modeled by the scene, use this noise type. 

Parameters:

| Parameter |  Description  |
|:---------:|:-------------:|
| `hit_prob` | Probability of a ray hitting a particle in one meter free space. |
| `return_prob` | Probability of a ray hitting dust returns to sender depending on particle distance |


![rmagine_noise_dust](../dat/img/rmagine_noise_dust.png)


Example CPU:


```cpp
#include <rmagine/noise/UniformDustNoise.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'

// make a copy to keep the unnoised ranges
Memory<float, RAM> ranges = res.ranges;

// Base class: Noise
float hit_prob = 0.0;
float ret_prob = 1.0;
NoisePtr noise = std::make_shared<UniformDustNoise>(
    hit_prob, ret_prob);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```

Example CUDA:

```cpp
#include <rmagine/noise/UniformDustNoiseCuda.hpp>
using namespace rmagine;

// what happend before:
// - data was simulated and stored into variable 'res'


// make a copy to keep unnoised ranges
Memory<float, VRAM_CUDA> ranges = res.ranges;

// Base class: NoiseCuda
float hit_prob = 0.0;
float ret_prob = 1.0;
NoiseCudaPtr noise = std::make_shared<UniformDustNoiseCuda>(
    hit_prob, ret_prob);

// apply noise
noise->apply(ranges);
// ranges now contains noise
```




---
> [<< Problem Modelling ](gettingstarted/ProblemModelling) | [Getting Started](gettingstarted) |
