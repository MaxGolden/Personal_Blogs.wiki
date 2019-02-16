```Matlab
load('cifar-10-batches-mat\batches.meta.mat');
label_name_10 = label_names;
load('cifar-10-batches-mat\data_batch_1.mat');
train_data = data;
train_label = labels;
```

```matlab
%% data preprocessing, select 100 images of 10 label as a new dataset
load ('cifar-10-batches-mat/data_batch_1.mat');
all_image_num = 1000;
sample_num = 100;
k_entry = 64;
image_allset = zeros(sample_num*10, 3072);
image_allindex = zeros(sample_num*10, 1);
for j = 0:9
    [index, ~] = find(train_label==j);
    for i = 1:sample_num
        image_allindex((100*j + i),:) = j;
        image_allset((100*j + i),:) = train_data(index(i),:);
    end
end
```

```matlab
%% convert the color model to HSV by calling rgb2hsv()
for i = 1: all_image_num
     image_ = image_allset(i,:);
     image_rgb = reshape(image_, [32,32,3]);
     image_hsv(i,:,:,:) = rgb2hsv(image_rgb);
end
```
```matlab
% stack all images as pixels matrix of (1000x32x32) x 3.
hsv_k = reshape(image_hsv,[32*32*all_image_num,3]);

% Randomly sample around 50,000 of them
offs = randperm(all_image_num*1024);
pixel_50000 = hsv_k(offs(1:50000), :);

% do kmeans() to compute a global palette.
[category, global_table] = kmeans(pixel_50000, k_entry);  
```
```matlab
% Compute the distribution
for k = 1:m
    h_global(k) = length(find(pixel_bin_offs_1 == k));
end
h_global = h_global / sum(h_global);

figure;
subplot(1, 2, 1); bar(h_global); grid on;
subplot(1, 2, 2); plot3(global_table(:, 1), global_table(:, 2), global_table(:, 3), '*' ); grid on;
xlabel('R'); ylabel('G'); xlabel('B');
```
```matlab
hist_allset = zeros(all_image_num, k_entry);
for i = 1:all_image_num
    image_1 = reshape(image_allset(i, :), [32 ,32, 3]);
    image_hsv = rgb2hsv(image_1);
    hsv_reshape = double(reshape(image_hsv,[32*32,3]));
    
    % data points and bin
    [n, dim] = size(hsv_reshape);
    [m, dim] = size(global_table);

    % compute the n_data_points x n_bins distance matrix
    dist = pdist2(hsv_reshape, global_table);
    [min_dist, pixel_bin_offs] = min(dist');

    % Compute the distribution
    for k = 1:m
        h(k) = length(find(pixel_bin_offs == k));
    end
    h = h / sum(h);
    hist_allset(i, :) = h;
end
```
```matlab
% Random select 2 images from dateset
index_dis = randi(1000, [2, 1]);

im1_index = index_dis(1, :);
im2_index = index_dis(2, :);
im1_hist =   hist_allset(im1_index,:);
im2_hist =   hist_allset(im2_index,:);

% eculidean distance
dist_ecu = pdist2(im1_hist, im2_hist);
% edu similarity
simi_ecu = 1 / (1 + dist_ecu);
```
```matlab
image_ran1 = randi(1000);
hist_ran1 = hist_allset(image_ran1, :);
label_ran1 = image_allindex(image_ran1, :);

dist_1000 = pdist2(hist_allset, hist_ran1);
[sorted_dis, index_dist] = sort(dist_1000(:),'ascend');

for i = 1:10
    top_10_label(i) = image_allindex(index_dist(i+1), :);
end
ratio = sum(top_10_label == label_ran1) /10;
```
```matlab
[f1,d1] = vl_sift(im1g) ;
[f2,d2] = vl_sift(im2g) ;

[matches, scores] = vl_ubcmatch(d1,d2) ;

numMatches = size(matches,2) ;

X1 = f1(1:2,matches(1,:)) ; X1(3,:) = 1 ;
X2 = f2(1:2,matches(2,:)) ; X2(3,:) = 1 ;
```

```matlab
clear H score ok ;
for t = 1:100
  % estimate homograpyh
  subset = vl_colsubset(1:numMatches, 4) ;
  A = [] ;
  for i = subset
    A = cat(1, A, kron(X1(:,i)', vl_hat(X2(:,i)))) ;
  end
  [U,S,V] = svd(A) ;
  H{t} = reshape(V(:,9),3,3) ;

  % score homography
  X2_ = H{t} * X1 ;
  du = X2_(1,:)./X2_(3,:) - X2(1,:)./X2(3,:) ;
  dv = X2_(2,:)./X2_(3,:) - X2(2,:)./X2(3,:) ;
  ok{t} = (du.*du + dv.*dv) < 6*6 ;
  score(t) = sum(ok{t}) ;
end

[score, best] = max(score) ;
H = H{best} ;
ok = ok{best} ;
```
```matlab
dist_kl_1 = im1_hist .* (log2(im1_hist)-log2(im2_hist));
```

```matlab
% find Nan and inf in the kl result and change to 0
idx=isnan(dist_kl_1) | isinf(dist_kl_1);
for i = 1:k_entry
    if idx(i) == 1
        dist_kl_1(i) = 0;
    end
end
```

```matlab
%Sum it and get the KL distance
dist_kl = sum(dist_kl_1);
% kl similarity
simi_kl = 1 / (1 + dist_kl);
```