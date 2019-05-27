https://ml-cheatsheet.readthedocs.io/en/latest/loss_functions.html

https://towardsdatascience.com/understanding-binary-cross-entropy-log-loss-a-visual-explanation-a3ac6025181a

https://stackoverflow.com/questions/46291253/tensorflow-sigmoid-and-cross-entropy-vs-sigmoid-cross-entropy-with-logits


# Code for cross entropy

import tensorflow as tf
p = tf.placeholder(tf.float32, shape=[None, 5])
logit_q = tf.placeholder(tf.float32, shape=[None, 5])
q = tf.nn.softmax(logit_q)

feed_dict = {
  p: [[0, 0, 0, 1, 0],
      [1, 0, 0, 0, 0]],
  logit_q: [[0.2, 0.2, 0.2, 0.2, 0.2],
            [0.3, 0.3, 0.2, 0.1, 0.1]]
}


init = tf.global_variables_initializer()

# Start training
with tf.Session() as sess:

    # Run the initializer
    sess.run(init)

    prob1 = tf.reduce_sum(-p * tf.log(q), axis =1)
    prob2 = p * -tf.log(q) + (1 - p) * -tf.log(1 - q)
    prob3 = p * -tf.log(tf.nn.softmax(logit_q)) + (1-p) * -tf.log(1-tf.nn.softmax(logit_q))
    prob4 = p * -tf.log(tf.nn.softmax(logit_q))
    prob5 = tf.nn.softmax_cross_entropy_with_logits(labels=p, logits=logit_q,dim=1)
    print(prob1.eval(feed_dict))
    print(prob2.eval(feed_dict))
    print(prob3.eval(feed_dict))
    print(prob4.eval(feed_dict))
    print(prob5.eval(feed_dict))
  

#output

[1.609438  1.5134332]

[[0.22314353 0.22314353 0.22314353 1.609438   0.22314353]
 [1.5134332  0.24865735 0.22214723 0.19875084 0.19875084]]

[[0.22314353 0.22314353 0.22314353 1.609438   0.22314353]
 [1.5134332  0.24865735 0.22214723 0.19875084 0.19875084]]

[[0.        0.        0.        1.609438  0.       ]
 [1.5134332 0.        0.        0.        0.       ]]

[1.609438  1.5134332]