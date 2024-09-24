# RMCTS

## 1. The "RMCTS"

This is an improved technique of the MCTS(Monte Carlo Tree Search)

## 2. Explained by the code


```c++
while (getTime()) {
    for (int depth = 0; getTime() && depth < 2; ++depth) {
        int _d = depth;

        for (int i = 0; i < my_team.size(); ++i) {


            if (father[i]->child.size() == 0)
                this->Expand(father[i], _d);

            int depth_p = this->Selection(father[i], &son[i], 1.0);

            my_team[i].angle = sorties[son[i]->num];
            my_team[i].thrust = 100.0;

            this->SimulateRM(my_team[i]);
            my_team[i].angletot = (int)(my_team[i].angletot + my_team[i].angle + 360.0) % 360;

            father[i] = son[i];


        }

    }

    For(all the player) {
        Calcul du score
        this->Backpropagation(son[i], score);
    }

}

Select best child of your root;


```

## 3. Way that run well

It uses this useful function who are a part of the "game". 👍 

```c++
int Selection(Node* root, Node** leaf, double scale){

        //std::mt19937 rng(std::random_device{}());
        //std::uniform_int_distribution<int> dexplor(1, 4);

        //long double explora = dexplor(rng);
        Node *node = root;
        int depth=0;
       
            
            for(int i = 0;i < node->child.size();++i){
                              
                //UCT
                if(node->child[i]->n != 0){
                    double ad = 0;
                    ad = sqrt(2.0*log(node->n) / node->child[i]->n);
                    node->child[i]->ucb = (long double)node->child[i]->score / (node->child[i]->n) + ad;
                    //cerr << node->child[i]->ucb << endl;
                }
                else{
                    node->child[i]->ucb = std::numeric_limits<long double>::max();
                }

                                              
                this->ITER++;

            }
            
            long double max_ucb= std::numeric_limits<double>::lowest();
            int ind = -1;
            for(int i = 0;i < node->child.size();++i){
            
                if(node->child[i]->ucb > max_ucb){
                    max_ucb = node->child[i]->ucb;
                    ind = i;
                }

                this->ITER++;
            }

    
                node = node->child[ind];
                depth++;
         

        *leaf = node;
        //cerr << "node="<< node << endl;
                
        return depth;


    }

    void Expand(Node *node, int depth){

        
        //direction
        for(int i = 0;i < 8;++i){
                        
            node->expand = true;
            Node *n = new Node();
            n->parent = node;
            n->depth = depth+1;
            n->num = i;
            this->ITER++;
            node->child.push_back(n);

        }

    }

    void Backpropagation(Node* node, double sc){

        // Backpropagation du score
        Node* par = node;
    
                        
        while(par != nullptr) {
            par->n++;  
            par->score += sc; 
            par->w++;
            this->ITER++;
            par = par->parent;
        }


    }


```

## 4. why it is runnong ALL STAR

Because it uses UCB to select a child who is a the move to run in the game.

```c++
ad = sqrt(2.0*log(node->n) / node->child[i]->n);
node->child[i]->ucb = (long double)node->child[i]->score / (node->child[i]->n) + ad;

```

Before the selection, you have to expand the current node if he has no child.

After that, we use the function Backpropagation to backpropagate the score and update the score of the nodes we pass.

## 5. Conclusion

The RMCTS is best than MCTS in the most of useful case. You can control the depth of the algorithm, what you don't do with the MCTS.

Hey use this like you want. YO MAN 🥇 💯 
