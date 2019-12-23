Welcome to the Geister-cpp-lib wiki!
```
#include "player.hpp"
#include "random.hpp"
#include "simulator.hpp"
#include <vector>
#include <iostream>

#ifndef PLAYOUT_COUNT
#define PLAYOUT_COUNT 100
#endif


class EP: public Player{
    uint32_t playoutCount = PLAYOUT_COUNT;
    cpprefjp::random_device rd;
    std::mt19937 mt;

    std::array<double, 70> expect;

public:
    EP(): mt(rd()), expect()
    {
    }

    virtual std::string decideRed(){
        std::uniform_int_distribution<int> serector(0, pattern.size() - 1);
        return pattern[serector(mt)];
    }

    void updateRate(Hand before){
        if(before.direct == Direction::North)
            expect[beforeHand.unit.name - 'a'] += 0.1;
    }

    virtual std::string decideHand(std::string res){
        Hand beforeHand = game.diff(Geister(res));
        updateRate(beforeHand);

        game.move(beforeHand);

        std::vector<char> redList;
        //赤確定
        redList.push_back(game.allUnit()[i].name);
    
        // 合法手の列挙と着手の初期化
        auto legalMoves = game.getLegalMove1st();
        auto action = legalMoves[0];
        // 勝率記録用配列
        std::vector<double> rewards;
        for(size_t i = 0; i < legalMoves.size(); ++i){
            rewards.push_back(0.0);
        }
        // 合法手の数だけ子局面を生成する
        std::vector<Simulator> children;
        for(size_t i = 0; i < legalMoves.size(); ++i){
            Geister tmp = game;
            tmp.move(legalMoves[i]);

            for(auto p : pattern){// 相手のコマのパターン全部のリスト
                for(auto r : redList){// 赤と断定したコマの名前のリスト
                    if(p.find(r) != std::npos){// 赤と断定したコマが含まれているパターンを探す
                        children.emplace_back(tmp，p);
                        break;
                    }
                }
            }        
        }
        // 規定回数のプレイアウトを実行
        for(size_t i = 0; i < playoutCount; ++i){
            rewards[i % children.size()] += children[i % children.size()].run();// プレイアウトの実行と結果の加算（勝：＋１，敗：－１，引分：０）
        }
        // 最大勝率の手を探す
        double maxReward = rewards[0];
        for(size_t i = 1; i < legalMoves.size(); ++i){
            if(rewards[i] > maxReward){
                maxReward = rewards[i];
                action = legalMoves[i];
            }
        }

        return action;
    }
};
```